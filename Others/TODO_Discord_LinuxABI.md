# ImplusOS で Discord を動かす — 記録と残課題

`Userland/Application/Discord` は、無改変の Linux 版 Discord（公式の
`Discord.tar.gz`）を Chromium・Firefox と同じ「方法 A」（Xorg を XSession が
WM ウィンドウに載せる経路、`TODO_Doom_Xorg_MethodA.md` §10）で動かす
ランチャーである。

## 1. 入手と配置 (2026-12-04)

- 版: **Discord 1.0.171, linux x64**（"distro" パッケージ）。
  `make -C Userland/Application/Discord fetch ARCH=x86_64` が
  `stable.dl2.discordapp.net` から取得し、sha256 を照合して `Resource/` に
  展開する（版・sha256 は同 Makefile にピン留め）。`Resource/` は
  `.gitignore` 対象で、通常の `make` はネットワークに触れない。
- tarball の中身は Electron 本体ではなく、小さなインストーラである:
  - `discord` — Rust 製ランチャー。自分の `/proc/self/exe` の隣の
    `launcher.conf` を読み、`$XDG_CONFIG_HOME/discord` にインストール済みの
    Discord があればそれを exec し、無ければ（初回）まず次を走らせる。
  - `updater_bootstrap` — Rust 製（winit + softbuffer の X11/Wayland
    ウィンドウ、tokio、hyper/rustls、brotli、SQLite の `installer.db`）。
    `updates.discord.com` のマニフェストを取り、Electron 本体
    （`full.distro`、brotli 圧縮 tar、約 94 MB）とモジュール群を
    `stable.dl2.discordapp.net` から落として `$XDG_CONFIG_HOME/discord` に
    インストールする。
- ランチャー `Start.c` は `discord` をそのまま（Linux デスクトップの
  `/usr/bin/discord` と同じように）起動する。uid/gid 1000（Electron は root
  でサンドボックスを拒む）。`$XDG_CONFIG_HOME` はインストール済みシステム
  では `/home/implus/.config`（再起動後も残る）、ライブメディアでは tmpfs の
  `/tmp/.config`（起動のたびに取り直す）。
- `Vendor/LinuxRuntime` に 3 パッケージを足した: `libxkbcommon-x11-0` と
  `libxcb-xkb1`（ブートストラップのウィンドウが dlopen する）、
  `libnotify4`（Electron が dlopen する）。dlopen されるだけなので
  `stage.sh` の `DLOPEN_SONAMES` にも載せた。
- デスクトップエントリ `com.ImplusOS.discord.desktop`（スタートメニュー）、
  `apps.list` / `desktop.icons` にも登録。

## 2. カーネルで直したもの

### 2.1 「Installation failed … Connect … Os { code: 22 }」— inet ソケットへの writev

hyper/rustls は TLS レコードを `poll_write_vectored` で書く、つまり
`writev(2)` を TCP ソケットに使う。Linux 互換層の `writev`/`readv` は
AF_UNIX とファイル（パイプ）しか知らず、inet ソケットの fd は
`syscall_file_write` に落ちて EINVAL になっていた。`Syscall_LinuxCompat.c`
に `linux_inet_readv`/`linux_inet_writev` を足し（ストリームはベクタごとに
recv/send、データグラムは 1 回の recvmsg/sendmsg 相当）、ブロッキング時は
read/write と同じ `linux_unix_block_retry` で待つ。

### 2.2 glibc の getaddrinfo が出す UDP の connect

glibc は RFC 3484 の宛先並べ替えのために、各候補アドレスへ UDP ソケットを
`connect(port 0)` して `getsockname` で送信元を調べ、次の候補の前に
`connect(AF_UNSPEC)` で外す。前者は EINVAL、後者は EAFNOSUPPORT だった。
`Syscall_Socket.c`: データグラムはポート 0 の connect を受け付け
（送信は EINVAL のまま）、`syscall_socket_disconnect()` を追加。
接続済み UDP の `getsockname` は経路のローカルアドレスを返す。

### 2.3 「Checking for updates…」で止まる — epoll の EPOLLET が到着を見落とす

この kernel の epoll は準備状態（レベル）を見るだけで、EPOLLET の「エッジ」は
「前回報告していないビットが立った」ことで代用している。AF_UNIX には到着
カウンタ（`rx_seq`）があって、レベルが立ったままの 2 度目の到着も拾える
（`TODO_Chromium_LinuxABI.md` §10.-5）が、それ以外の fd には無かった。

tokio（mio）は I/O スレッドを起こすのに eventfd を `EPOLLIN|EPOLLET` で
登録し、**読み戻さない**。最初の `write(eventfd)` で可読になったまま
二度と下がらないので、2 回目以降の起床はすべて失われ、I/O スレッドは次の
タイマーまで眠った。ブートストラップはマニフェストを受け取った後、次の
リクエストを出せないまま 90 秒（リクエストのタイムアウト）止まっていた。
Linux は EPOLLET の eventfd・パイプ・ソケットで、書き込み／到着のたびに
待ち手を起こす。

修正: 到着カウンタを全種類に持たせ、`epoll_fd_ready_seq()` が返す。
- eventfd: `write_seq`（書き込みごと）。
- パイプ: 読み端の `write_seq`（`syscall_file_ready_seq()`）。
- TCP: `tcp_connection_t.event_seq`（セグメント受信ごと、リスナーは
  ハンドシェイク完了ごと）、`tcp_event_seq()`。
- UDP: バインディングの `arrivals`、`udp_user_rx_seq()`。
- ソケット側の窓口は `syscall_socket_event_seq()`。

### 2.4 「Installation failed: Other(Input/output error (os error 5))」— ディレクトリの rename

ダウンロード後、アップデータは `full.distro` を
`.app-1.0.172.installing/` に展開し、それを `rename(2)` で `app-1.0.172` に
する。`vfs_rename()` はファイルの中身を新しい名前にコピーして元を消す実装
しか無く、ディレクトリは扱えずに EIO を返していた。

修正:
- `vfs_driver_t` に任意フック `rename`（0 か負の errno、他所のパスなら
  `VFS_RENAME_NOT_MINE` = -EXDEV）を追加。`vfs_rename()` はそれを先に試し、
  無ければ従来どおり通常ファイルをコピーする。ディレクトリでフックが無い
  ときは EXDEV（mv(1) などは自分でツリーをコピーする）。戻り値は errno に。
- tmpfs は全ノードをフルパスでキーにしたスロットなので、rename は付け替え:
  スロット（とディレクトリなら配下全部）がデータ・モード・時刻・開いて
  いる fd ごと新しい名前になる。置き換え、EISDIR / ENOTDIR / ENOTEMPTY /
  EINVAL（自分の中へ）/ ENAMETOOLONG / マウントポイントは EBUSY。
  `mkdir` されていない暗黙のディレクトリも動かせる。
  `Core/vfs/Tests/tmpfs_test.c` に rename の検査を追加。
- `renameat2(RENAME_NOREPLACE)` を守る（既存なら EEXIST）。
  `RENAME_EXCHANGE`/`RENAME_WHITEOUT` は EINVAL。

### 2.5 「Starting…」のまま進まない・スピナーが止まっている — timerfd_settime の引数

インストールが終わってもセットアップウィンドウが「Starting…」のまま
で、ロゴのスピナーも止まっていた（「Checking for updates…」の間も
止まっていた。ダウンロード中に回って見えたのは、進捗通知のたびに
起こされていたから）。

ウィンドウ側のイベントループ（winit の X11 バックエンド → calloop →
`polling` クレート）は、有限の待ちを「timerfd を一発で仕掛けて
`EPOLL_CTL_MOD` で登録し直し、`epoll_wait(-1)`」で実装している。
互換層の `timerfd_settime` は引数を取り違えていた:

- `struct itimerspec` は `{ it_interval; it_value; }`（間隔が先）なのに、
  `new_value` の前半（一発タイマーでは 0 の間隔）を `it_value` として
  読んでいた → 仕掛けるたびに**解除**していた。
- `it_interval` を第 4 引数（`old_value`、書き戻し先）から読んでいた。
  `old_value` が NULL だと EFAULT。
- `TFD_TIMER_ABSTIME` を無視していた。
- `timerfd_gettime` は構造体を arg2 と arg3 に分けて書いていた
  （arg3 は無関係なレジスタ）。

修正: Linux の並びで読み書きし、`old_value` には直前の設定を返す。
`TFD_TIMER_ABSTIME` はタイマーの時計（`timerfd_create` の clockid を
記録: REALTIME/REALTIME_ALARM は壁時計、それ以外は単調時計）で解釈する。
不正な clockid・flags は EINVAL。期限はミリ秒に**切り上げ**（早く
発火しない。切り捨てでは 16.6 ms のフレームタイマーが 16 ms で起き、
残り 0.6 ms で仕掛け直すと期限が「今」になって空回りした）。
i386 の front end はもともと Linux の並びで変換していたので、そのまま
正しくなる。

### 2.6 「Bootstrap installed no usable host」— fchmod と statx

インストールが終わっても、ランチャー `discord` が
「Bootstrap installed no usable host」で終了していた。

- **fchmod(2) が何もしていなかった。** Rust の tar クレートは各ファイルを
  0644 で作り、展開後に `fchmod()` でアーカイブ上のモードにする。fd から
  ノードのモードへたどる手段が無く、成功を返すだけだったので、Electron
  本体 `app-1.0.172/Discord` に実行ビットが付かず、ランチャーが候補から
  外していた。修正: `linux_fchmod()` が開いているファイルを
  `vfs_set_file_mode()` に渡す（VFS の `set_mode` フックは
  `(path, file, mode)` を受け取り、tmpfs はファイル側のスロットを書き換える。
  開いた後で unlink されたスロットは触らない）。ディレクトリの fd はパスで
  `chmod` する。ソケット・パイプなどは成功だけ返す。
- **statx(2) が常にシンボリックリンク自体を返していた。** Rust の
  `fs::metadata()` は statx なので、ファイルを指すリンクが「ファイルでも
  ディレクトリでもない」と報告されていた。`AT_SYMLINK_NOFOLLOW` が無い限り
  `newfstatat()` と同じく最後の要素をたどる。

（2026-12-12 再発）`/home` を FAT32 に移したあと、同じ表示でまた止まって
いた。FAT32 はモードを保存しないので `fchmod` が効かず、`statx` が既定の
0644 を返していたため。モードを持たないディスク／光学メディアのファイルは、
Linux の vfat と同じく実行可能（0755）と答えるようにした
（`linux_unstored_file_mode()`、`Compat/Linux/Syscall_LinuxCompat.c`）。

### 2.7 Electron のログが serial に出ない — 0/1/2 の fstat

何もつながっていない 0/1/2 は serial に書かれるコンソールだが、fd 表に
エントリが無いので `fstat()` が EBADF だった。Electron はこれを「stdio が
閉じている」と読み、3 つとも `/dev/null` に `freopen()` し直す
（`FixStdioStreams`）。そのため Discord の `console.log()` も translator の
strace も serial に出なかった。修正: `/dev/console`（5:1、`crw--w----`）
として報告する。tty ではない（TCGETS は ENOTTY）ので、Node.js は普通の
`write()` で書く。

### 2.8 prctl の PR_SET_PTRACER / PR_SET_VMA

- `PR_SET_PTRACER`（'Yama'）: 広げる ptrace スコープが無いので 0 を返す。
  ENOTSUP だったため、Electron／Chromium の全プロセスが
  `crashpad_client_linux.cc: prctl: Operation not supported` を出していた。
- `PR_SET_VMA`（'SVMA'、無名マッピングの命名）: V8 と PartitionAlloc が
  予約のたびに呼ぶ。0 を返す。
- 以前の `case 45u`/`case 53u` についていたコメントは誤り（それぞれ
  `PR_SET_FP_MODE` と `PR_SET_SPECULATION_CTRL`）で、直した。

### 2.9 子プロセスが exit 191、「GPU process isn't usable」— rt_tgsigqueueinfo

Crashpad のシグナルハンドラは、ダンプを取った後に元のシグナルを
`rt_tgsigqueueinfo(2)` で自分に送り直す。これが ENOSYS だと
`_exit(191)` する。ブラウザは子の終了を exit_code 48896（191 << 8）として
受け取り、GPU プロセスを何度か作り直したうえで「GPU process isn't usable.
Goodbye.」で終了していた。本当の死因（下の 2.10 の CHECK による
SIGTRAP）はこれに隠れていた。

修正: `rt_sigqueueinfo`（x86_64 129、i386 178）と `rt_tgsigqueueinfo`
（x86_64 297、arm64 240、i386 335）を実装した。siginfo の先頭 3 語だけ
読み、`tgkill`/`kill` と同じ経路で配送する（pid は名前空間を通して変換）。
子はシグナルで死んだと報告されるようになった（status 133 = SIGTRAP）。

### 2.10 Electron の子プロセスがすべて SIGTRAP — tmpfs の open_count と古いサイズ

Discord の Electron は共有メモリを `/dev/shm` のファイルで作る（同梱の
Chromium 160 は memfd）。手順は:

1. `open("/dev/shm/.org.chromium.Chromium.XXXX", O_RDWR|O_CREAT|O_EXCL)`
2. 同じパスを `open(O_RDONLY)`（読み取り専用の領域として子に渡す方）
3. `ftruncate`、`unlink`
4. RW 側を `mmap` して書き込み、RW 側を close
5. RO 側の fd を子に渡す。子は `fcntl(F_GETFL)` の後
   `mmap(PROT_READ, MAP_SHARED)` で読む

仮名化ソルト（pseudonymization salt）がこの経路で渡り、子が 0 を読むと
CHECK で SIGTRAP になる。0 を読んでいた理由は 2 つ:

- **unlink がスロットを解放していた。** VFS は `vfs_find_file()` の結果を
  必ず `close_file()` に返す（FS_VFS_Bridge は find で確保し close で
  解放する）。`vfs_unlink()` も対象をまず探してから閉じる。tmpfs は
  `open_file()` だけで `open_count` を数えるのに、`close_file()` は
  探しただけのものでも 1 引いていた。そのため unlink の時点で数が 0 になり、
  fd がまだ 2 本開いているのにスロットが解放されていた。
  修正: `driver_data`（スロットへのポインタ）の bit 0 を「`open_file()` が
  数えた」印にし、`close_file()` は印のあるものだけ引く。
- **RO 側の fd のサイズが 0 のままだった。** fd 層の
  `kernel_open_file_t.file.size` は open 時の写しで、RO 側は
  `ftruncate` の前に開かれている。`fstat` と `mmap`（範囲の検査）がこれを
  見ていた。修正: tmpfs は `get_file_size` で生のサイズを返し、fd 層は
  `tmpfs_file_size_now()` で read／pread／O_APPEND／SEEK_END／fstat
  （`syscall_file_get_file_info`）の前にサイズを合わせ、読みキャッシュを
  捨てる。4 KiB 未満の読みはキャッシュを経由するが、tmpfs では持ち越さない。

ホストのテスト: `bash Kernel/Source/Core/vfs/Tests/run.sh` の
`test_open_count`（RW と RO の open → truncate → 探して閉じる → unlink →
書いて RW を閉じる → RO 側でサイズ・中身・共有マッピングを確かめる）。
修正前の TmpFS.c では 3 つの検査が落ちる。

これで GPU・ネットワーク・ストレージ・レンダラの各プロセスが落ちなくなり、
スプラッシュが「launching」まで進んでメインウィンドウ
（`discord.com/app`）が作られるようになった。

### 2.11 メインウィンドウが応答しない — `--no-zygote` レンダラに届く共有メモリが EBADF

Discord のメインウィンドウは nodeIntegration 付きのため、そのレンダラは
zygote からではなく `--type=renderer --no-sandbox --no-zygote` として
ブラウザが fork + exec する。そのレンダラが起動直後に

    platform_shared_memory_region_posix.cc:47] fcntl(105, F_GETFL) failed: Bad file descriptor (9)

を出し、ウィンドウは `webContents.unresponsive` になった。
コマンドラインで渡る領域（field trial = fd 6、ソルト = fd 10、V8 スナップ
ショット = fd 103。fork した子が `dup2` で並べる）は正しく届いていた。
EBADF になるのは、その後 Mojo のチャネルで（SCM_RIGHTS で）送られる
`/dev/shm` の領域だった。

**原因**: SCM_RIGHTS で送ったファイル（`USOCK_PASS_FILE`）は、キューに
ある間それ自体の参照を持っていなかった。送信時に「受け側エンドポイントを
持つ全プロセス」をファイル表のスロットの所有者に加え、受信時にもう一度
加えるだけだった（所有者はプロセスごとの 1 ビットなので、fd として
持っている分と区別できない）。`--no-zygote` のレンダラはブラウザの fd を
すべて持ったまま fork され、exec で close-on-exec のものを閉じる。その中に
送信途中の領域があると、そこで所有ビットが消える。ブラウザも送った直後に
自分の fd を閉じるので、受信前にスロットが解放され、受け側には死んだ
番号が渡っていた（再利用されていれば別のファイルが渡る）。memfd
（`USOCK_PASS_SHM`）は共有メモリ側に参照カウントがあるので、
Chromium 160 では起きない。

**修正**（`Syscall_File.c`、`IPC/UnixSocket.c`）:
- `kernel_file_t.inflight`: そのスロットを運んでいる未受信のメッセージ数。
  `syscall_file_pass_hold()`（送信時）、`syscall_file_pass_adopt(fd, pid)`
  （受信時。メッセージの参照が受け手の所有に変わる）、
  `syscall_file_pass_drop()`（受け取られずに捨てられたとき）。
- 最後の所有者が閉じても `inflight` が残っていれば解放せず、
  `owner_pid = -1`（どのプロセスも持っていない）として残す。
- 送信時に受け側エンドポイントの全保持者へ所有権を配るのをやめた。受け取った
  プロセスだけが所有者になる（配っていた分は、受け取らないプロセスが
  終了するまで `/dev/shm` のファイルを生かしていた）。
- `dup2` は送信途中のスロットを上書きしない（EACCES）。dup 系のコピーは
  `inflight` を引き継がない。

あわせて、exec 時にファイル表の `FILE_FD_CLOEXEC` で閉じる処理を
Linux プロセスには適用しないようにした（`ProcessManager_Create.c`、
`lxfd_table_exists()`）。Linux プロセスの fd 番号と FD_CLOEXEC は
プロセスごと（`Linux_FdTable.c`）で、exec 成功後に互換層が
`lxfd_exec_close_cloexec()` で閉じる。ファイル表側のフラグは
`pipe2(O_CLOEXEC)` などが立てるだけで、`dup2`・`F_SETFD` では変わらない。
このため、子が `dup2` で exec 越しに渡そうとした fd まで閉じていた。

### 2.12 ログイン画面が出ない（メインウィンドウが暗いまま固まる）— epoll の入れ子

2.11 のあと、メインウィンドウ（`discord.com/app`）は開くが中身が暗いまま
（Discord 自身のタイトルバーのボタンだけ）で、そのうち DevTools にも
応答しなくなった。CDP で見ると、ページは読み込みを終え（`complete`、
スクリプト 467 本）、`#app-mount` は読み込み中の表示（`div.loading_…`）
から `/login` へ遷移してログインフォームの DOM まで作ってから止まって
いた。`Debugger.pause` も効かない（JS ではなくネイティブで止まっている）。

レンダラのダンプでは、メインスレッドが futex で待っていた。待っている
値は 0x66 = 102 で、アドレスはスレッド 102 のスタック上端（glibc の
`struct pthread`）だった。つまり `pthread_join(102)` で、スレッド 102 は
`epoll_wait(epfd 0x18, maxevents 1, timeout -1)` から一度も戻っていない
（作られてからのシステムコールは 4 回）。これは Electron の embed スレッド
（`NodeBindingsLinux::PollEvents`）である。Electron は自前の epoll を作り、
そこに libuv のバックエンドの epoll（fd 12）を `epoll_ctl(ADD)` で入れて、
embed スレッドがその epoll で待つ。libuv に何か起きると embed スレッドが
起き、メインスレッドに `uv_run()` を頼む。

その `epoll_ctl(0x18, ADD, 0xc)` が EBADF（-9）だった。カーネルの
`epoll_fd_is_addressable()` は epoll の fd（0x4000 + 番号）を監視対象として
受け付けず、epoll の入れ子は常に失敗していた。外側の epoll は空のままなので、
次のことが起きていた。

- レンダラの libuv の処理（fs、子プロセス、`uv_async`）は、libuv の
  タイマーがたまたま切れたときにしか進まない。
  タイマーが無ければ embed スレッドは永遠に起きない。
- `/app` から `/login` へページを読み直すとき、Electron は Node の
  バインディングを畳む。libuv の async の eventfd（0x17）に書き、
  embed スレッドを join する。しかしスレッドは起きず、メインスレッドが
  そこで止まった。
- ブラウザ（メインプロセス）側も同じで、Node の処理はタイマーの粒度でしか
  進んでいなかった。起動全体が遅かったのは主にこのため。

**修正**（`Core/syscall/Syscall_Epoll.c`）:
- epoll の fd を `epoll_ctl` の対象として受け付ける。自分自身を入れようと
  すると EINVAL。
- `epoll_nested_poll()`: 中の epoll は、そこで `epoll_wait()` すれば
  今なにか返るときに EPOLLIN。中の EPOLLET の記録は中で待つ側のもの
  なので、計算は同じだが書き換えない（のぞくだけ）。入れ子の深さは
  Linux と同じ 4 まで（循環しても無限に再帰しない）。
  `poll()`／`select()` から epoll の fd を見ても同じ答えになる。
- 起こし方は追加不要。待ち手はみな大域の `poll_wait` に寝ており、中の
  epoll の要素を準備完了にした `poll_wait_notify()` が外側の待ち手も
  起こす。外側は再走査でここを通る。
- 閉じた中の epoll は、既存の `syscall_epoll_forget_fd_for()` で保持者の
  集合から外れる。万一残っていても、EPOLLERR ではなく 0 を返す。

結果（arm64、HVF、`-smp 6`、8 GiB）: 起動から約 1.5 分で
ログイン画面（「Welcome back!」、メールアドレス・パスワード欄、
QR コードでのログイン）が表示され、入力欄に文字を打てる。QR コードが
出るのは、リモート認証の WebSocket もつながっているということ。
メインウィンドウが開くまでの時間も、修正前の約 3.5 分から約 25 秒に
縮んだ。

### 2.13 レンダラが落ちたあとの自動再読み込みが真っ黒のまま — fd の上限 1024

ログイン後にレンダラが落ちる（2.14）と、Discord は
`[WebContents] crashed ... reloading` でページを読み直す。しかし画面は
黒いままだった。CDP の `Page.crash` でレンダラを落とすと再現する
（status 133）。読み直したページのスクリプトは、すべて
`net::ERR_INSUFFICIENT_RESOURCES` で読み込みに失敗していた。

原因は network service（`--utility-sub-type=network.mojom.NetworkService`）
の fd 不足だった。Linux プロセスの fd 表（`Compat/Linux/Linux_FdTable.c`）
は 1024 個の固定長で、`setrlimit`／`prlimit64(RLIMIT_NOFILE)` は受け付ける
だけで何もしていなかった。Chromium はブラウザ起動時に
`base::IncreaseFdLimitTo(8192)` で上限を上げ、子プロセスもそれを前提に
する。network service は応答 1 本ごとに `/dev/shm` のデータパイプ
（約 2 MiB）を 1 つ持ち、simple cache はファイルを最大 512 個ほど開いて
おく。キャッシュから一度に読み直すと、合計が 1024 を超えた（実測:
`/dev/shm` 453 個 + キャッシュのファイル 533 個）。

**修正**:
- `Linux_FdTable.c`: fd 表を可変長にし、本物の RLIMIT_NOFILE を持たせた。
  ソフト上限 1024、ハード上限 `LXFD_MAX` = 4096（Linux の `fs.nr_open`
  に当たる）。表は足りなくなったら倍に伸ばす。上限は fork で子に、exec
  後もそのまま引き継がれる。`dup2` でソフト上限以上の番号を指すと EBADF、
  空きが無ければ EMFILE。
- `Syscall_LinuxCompat.c`: `prlimit64`／`setrlimit` で NOFILE を設定できる
  ようにした（`cur > max` は EINVAL、4096 超は EPERM）。それ以外の資源は
  これまで通り受け付けるだけ。`setrlimit` は `prlimit64` に回すようにした
  （以前は何もせず 0 を返していた）。古い値の受け取り先なしで
  `prlimit64` を呼ぶと EFAULT になっていたバグ（括弧の付け方）も直した。
- `/proc/self/limits` の「Max open files」も、そのプロセスの値を出す。
- `config.h`: システム全体の fd 表 `OS_CONFIG_FILE_MAX_FD` を 2048 → 4096。
- 診断: 足りなくなったとき serial に理由を出す。Linux プロセスの fd が
  尽きたら `[OS] [FD] pid N: all M descriptors in use ...`（種類ごとの数と、
  ファイルならマウント別・サイズ別の内訳）、全体の表が尽きたら
  `[OS] [FILE] descriptor table full ...`（使っている上位 3 プロセス）、
  共有メモリのオブジェクト表（1024 個）が尽きたら
  `[OS] [SHM] all N shared-memory objects in use`。どれも数百回に 1 回だけ
  出す。

結果: `Page.crash` で 3 回落としても、毎回 8〜10 秒で読み直して描画まで
進んだ。EMFILE も `ERR_INSUFFICIENT_RESOURCES` も出なかった。

### 2.14 ログイン直後にレンダラが SIGILL（status 132）— libffmpeg の PBLENDVB

ログインに成功し、`/app` に移ってゲートウェイの HELLO を受け取った直後、
レンダラが SIGILL（`exit ... status=132`、exitCode 33792）で落ちていた。
本物のアカウントは使わずに再現できる。偽のトークンを localStorage に
置いて読み直し、CDP の Fetch で API の 401／403 を 503 に書き換える。
するとクライアントはログアウトせずゲートウェイにつなぎ、HELLO →
IDENTIFY → 4004（認証失敗）の途中で同じように落ちる。

translator の SIGILL のログにモジュール名を出すようにした
（`signal.c` の `guest_module_of()`）。`/proc/self/maps` は、ファイルの
private mmap に名前を出さない（カーネルが中身を無名メモリに写すため）。
そこで ld.so の `DT_DEBUG` → `r_debug` → `link_map` をたどり、各
オブジェクトの範囲を ELF の phdr から求める。これで落ちた場所が
`libffmpeg.so + 8f67d` の `pblendvb %xmm0,%xmm3,%xmm2`（SSE4.1）と
分かった。FFmpeg の CLMUL 版 CRC で、CPUID の PCLMULQDQ だけを見て
SSE4.1 を確かめずに使う。translator の CPUID は SSE4.x を報告しないが、
PCLMULQDQ はホストに PMULL があれば報告する。現実の CPU に、PCLMULQDQ が
あって SSE4.1 が無いものは無い。

**修正**（`Userland/Application/Translator`）:
- `x86_sse.c`: SSE4.1 を全部実装した（PBLENDVB／BLENDVPS／BLENDVPD、PTEST、
  PMOVSX／PMOVZX、PMULDQ、PCMPEQQ、PACKUSDW、PMIN／PMAX、PMULLD、
  PHMINPOSUW、MOVNTDQA、ROUNDPS／PD／SS／SD、BLENDPS／PD、PBLENDW、
  INSERTPS、DPPS／DPPD、MPSADBW。挿入・取り出しは以前からある）。SSE4.2 は
  PCMPGTQ と CRC32。文字列比較（PCMPxSTRx）は未実装。CPUID は変えない
  （報告しないまま）。
- `x86_jit.c`: `sse3_known()` に上の命令を加え、JIT から interpreter の
  ヘルパーを呼ぶ。フラグを書く PTEST だけは命令ごと interpreter に渡す。
- `Tests/x86_diff.c`: `t_sse41()` を追加した（xmm0 のマスク、即値すべて、
  NaN・非正規化数を含むレーン、メモリ形式）。ゲスト（arm64、JIT）での
  58,621 行が Rosetta の出力と一致した。PTEST だけは ZF・CF しか比べない。
  SDM では AF・OF・PF・SF を 0 にし、translator もそうするが、Rosetta は
  それらを変えないため。

結果（arm64、HVF、8 GiB）: 偽のトークンで HELLO → IDENTIFY → 4004 →
`/login` まで進み、レンダラは落ちずにログイン画面を描き直した（SIGILL、
status 132 ともに 0 件）。同じイメージで `Page.crash` で落としても、
約 14 秒以内に読み直してログイン画面が出た（2.13 との組み合わせ）。

Discord 1.0.172 の `libffmpeg.so` と `Discord` 本体を逆アセンブルし、
SSSE3 より新しい命令の数を数えた。`libffmpeg.so` で CPUID を見ずに
通りうるのは上の SSE4.1 だけ（AVX は CPUID で分岐している）。
`Discord` 本体には SSE4.1／4.2、BMI1/2、POPCNT、ADX、SHA、AVX 系も
あるが、BoringSSL・Skia・libyuv・dav1d などの CPUID 分岐の先にある。
PCMPxSTRx と CMPXCHG16B は無かった。

## 3. 調べ方のメモ

- `/etc/ImplusOS/linux-env/discord.env` に
  `XL_STRACE=1`, `XL_STRACE_MATCH=updater_bootstrap` を置くと、
  ブートストラップ（`discord` が exec するので env を引き継ぐ）の
  システムコールが serial に出る。ダウンロード中は量が多いので
  `XL_STRACE_ONLY=` で絞る。`XL_DUMP=20` + `XL_DUMP_MATCH=` で 20 秒ごとに
  全スレッドのレジスタとシステムコール数が出る（どのスレッドが何で
  寝ているか）。
- ブートストラップの子プロセスが 2 回 status 127 で終わるのは正常:
  OS 判定（os_info クレート）が `lsb_release -a` と `getconf LONG_BIT` を
  試し、どちらも無いだけ。続けて `/etc/os-release` などを読む。
  vfork 子の exec 失敗は stderr が親へのパイプに付け替えられた後なので
  strace に出ない。
- `bootstrap.log` は `$XDG_CONFIG_HOME/discord/` に、失敗時だけ書かれる。
- Electron 本体（`app-1.0.172/Discord`）とその子を追うには
  `XL_STRACE_MATCH=app-1.0.172/Discord`。`|` で区切ると複数指定できる
  （`XL_STRACE_MATCH=--no-zygote|--type=gpu-process`）。照合する文字列は
  ゲストの argv 全体。トレース中のプロセスが exec した子は `-strace` で
  トレースを引き継ぐ。どのプロセスかが分かるように、translator は
  トレース開始時にゲストの argv を `strace: ...` として 200 文字ずつ
  分けて出す（serial は長い行を落とす）。fork した子が exec 前に行う
  `dup2` の並べ替えも、`translator[子の pid]` として出る。
- `ELECTRON_ENABLE_LOGGING=1` で Chromium の `LOG(ERROR)` とレンダラの
  `console.*`（`INFO:CONSOLE`）が serial に出る。Discord 自身の
  `blackbox:` 行（`webContents.created`、`window.created`、
  `webContents.unresponsive` など）がウィンドウの進み具合の目安になる。
- 子プロセスの死因は `[app] exit pid=N status=S`。133 は SIGTRAP
  （Chromium の CHECK）、139 は SIGSEGV、143 は SIGTERM（ブラウザが
  止めた）、191 << 8 = 48896 は Crashpad の再送失敗（2.9）。
- strace を広く有効にすると、システムコールが 1 行ずつ serial に出るので
  何倍も遅くなり、タイミングに依存する問題は再現しなくなることがある。
- `XL_DUMP` を zygote プロセス（`--type=zygote`）に当ててはいけない。
  当てると zygote が起動 0.5 秒で SIGTRAP（status 133）で落ち、ブラウザも
  終了した。ダンプ用のスレッドが増えたことで、zygote の「単一スレッド
  であること」の CHECK に掛かったと見られる。
  `XL_DUMP_MATCH=--no-zygote` は `--no-zygote-sandbox` にも当たるので、
  exec されたレンダラだけを狙うなら `--renderer-client-id` で照合する。
  ブラウザ本体に当てても起動しない（`setuid_sandbox_host.cc: The SUID
  sandbox helper binary was found, but is not configured correctly` の
  FATAL。マルチスレッドではユーザー名前空間に入れず、SUID サンドボックスへ
  回ったと見られる）。
- `/Userland/Discord/Resource/launch.args` に書いたスイッチは `discord` →
  `updater_bootstrap` → Electron 本体へそのまま渡る。
  `--remote-debugging-port=9222 --remote-allow-origins=*` と QEMU の
  `hostfwd=tcp:127.0.0.1:19222-:9222` で、ホストから DevTools プロトコル
  （CDP）につながる（`/json/list`、`Runtime.evaluate`、
  `SystemInfo.getProcessInfo`）。DOM の状態（`#app-mount` の中身）を
  直接見られる。ページが固まったら `Debugger.pause` を送る。止まれば JS の
  スタックが取れる。止まらなければ JS ではなくネイティブ（futex など）で
  止まっているので、`XL_DUMP` に切り替える（2.12）。
  `Debugger.enable` は応答があるうちに済ませておく。
- translator の strace の行は `translator[pid]` で、スレッドの区別は
  付かない。引数は 16 進、戻り値は 10 進。
- `XL_DUMP` で futex 待ちのスレッドを見るとき、`rdx`（待つ値）が他の
  スレッドの tid で、アドレスがそのスレッドのスタック上端なら
  `pthread_join` である。
- レンダラを落としたあとの振る舞い（2.13）は CDP の `Page.crash` で
  試せる（status 133）。`SystemInfo.getProcessInfo` で pid とプロセスの
  種類（renderer、utility の network service など）の対応が取れる。
- ログイン後の処理は、本物のアカウントなしで途中まで試せる（2.14）。
  iframe 経由で localStorage の `token` に偽のトークン（JSON 文字列）を
  置いて読み直す。`Fetch.enable`（`https://discord.com/api/*`、
  `requestStage: "Response"`）で 401／403 を 503 に差し替えると、
  クライアントはログアウトせずにゲートウェイへつなぎ、HELLO → IDENTIFY →
  close 4004 まで進む。4004 のあとは `/login` に戻る。
- 資源不足は serial に出る: `[OS] [FD]`（Linux プロセスの fd）、
  `[OS] [FILE]`（全体の fd 表）、`[OS] [SHM]`（共有メモリの
  オブジェクト）。Chromium 側では `net::ERR_INSUFFICIENT_RESOURCES` が目印。
- translator の SIGILL の行（`... SIGILL (code 2) at pc ...`）の続きに、
  `in <モジュール> + <オフセット>` が出る。モジュールのファイルを
  ホストの `x86_64-elf-objdump -d` で逆アセンブルし、そのオフセットを見れば
  命令が分かる。

## 4. 残課題

- 確かめたのは arm64（翻訳実行）だけ。x86_64 のカーネルはビルドが通る
  ことだけ確かめた（Discord はそちらではネイティブで動くはずだが未起動）。
- 2.12 で epoll の入れ子が通るようになったので、これまで EBADF で別の道に
  逃げていたプログラムの振る舞いが変わりうる。同じイメージで Chromium
  （example.com の表示）と Firefox（初回起動画面）の起動は確かめた。
  Wine・GTK アプリ・Xorg 単体は確かめていない。
- ログインそのもの（アカウントでのログイン、その後のメイン画面、音声）は
  試していない。偽のトークンでゲートウェイの 4004 まで進むことだけ
  確かめた（2.14）。本物のログインで READY を受け取ったあとは、
  別の命令や資源不足に当たるかもしれない。
- 2.13 で fd の上限を本物にしたので、`setrlimit(RLIMIT_NOFILE)` を
  下げるプログラムは EMFILE に当たるようになった（Linux と同じ）。
- 共有メモリ（`/dev/shm`、`memfd`）は作った時点で全部のページを確保する。
  network service のデータパイプは 1 本約 2 MiB なので、2.13 の場面では
  ピークで約 0.9 GB になった。8 GiB では足りているが、遅延確保にしたい。
- translator は SSE4.2 の文字列比較（PCMPxSTRx）、CMPXCHG16B、AVX を
  実装していない（CPUID でも報告しない）。CPUID を確かめずに使うコードが
  あれば、同じように SIGILL になる。

- インストール済みシステムでは `$XDG_CONFIG_HOME` が `/home/implus` の
  ディスク上にあり、そのファイルシステム（モジュールの FAT32/exFAT、
  `FS_VFS_Bridge.c`）には rename フックが無い。ディレクトリの rename は
  EXDEV になるので、ディスクへのインストールはまだ失敗するはず。
- `/proc` 以下のディレクトリの一覧が常に空になる。ProcFS の `readdir` は
  エントリを 0、終わりを -1 で返すが、VFS の約束（tmpfs・DevFS・SysFS・
  モジュールの FS）は「>0 がエントリ、0 が終わり」。`getdents64` は最初の
  `.` で終わりと判断して 0 を返し、ネイティブの `SYSCALL_FILE_READDIR` は
  0 のエントリをコピーしない。Chromium の `LaunchProcess` は fork した子で
  `/proc/self/fd` を読み、渡す fd 以外を閉じてから exec するが、閉じる
  ものが見つからず、`--no-zygote` のレンダラはブラウザの close-on-exec
  でない fd を全部持ったまま起動している。直すのは簡単（戻り値を 1／0 に
  する）。ただし Chromium のサンドボックスは `/proc/self/fd` にディレクトリ
  の fd があると入らない（`ProcFS.c` のコメント）ので、直したら
  Chromium・Firefox の起動を確かめること。
- strace を広く有効にした実行（run p）で、約 220 秒後にメモリ不足
  （`demand-zero: no free page`、8 GiB）になりブラウザが SIGSEGV で
  終わった。strace の出力量が原因か、2.11 で直した「送信時に全保持者へ
  配った所有権」が `/dev/shm` の領域を生かし続けたのが原因かは
  切り分けていない。2.11 の修正後、strace なしでは再現していない。
