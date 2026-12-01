# NetBSD/i386 for Intel Galileo Gen1（非公式）

NetBSD/i386をIntel Galileo Gen1で動くようにしたものです。
Gen1とはGen2ではない、それより前の製品という意味で、正式な製品名ではありません。UARTがフォーンジャックになっているやつがGen1です。

[主な修正点](https://github.com/EstSuzume/NetBSD-src/commit/1fbd47cace2eb9a968d1ee6887ce3ca63da7486d)は：
- UART
  - 16550との挙動違い
  - pucコンソールをuvm, pmap初期化前から使えるようにする
- SDHCのHighSpeed bitを立てないようにする（立てると書き込みができなくなる）
- Ethernetを使えるようにする（`dwc_gmac` (awge) そのもので、fdtにぶら下がる実装しかないので、pciにぶら下げただけ）
- efibootを `-march=i686 -mtune=i686` で作るのをやめる（586でUEFIというのが想定されてない）
- Isolated Memory Regionsを開放する

あと、通常のNetBSD/i386バイナリだと[Intel QuarkのErrata No.24](https://www.intel.com/content/www/us/en/content-details/329677/intel-quark-soc-x1000-specification-update.html)にひっかかります。

> ### 24. Possible Incorrect CPU Operation with LOCK Prefix Instructions Under Specific Circumstances
> <dl>
> <dt>Problem:</dt><dd>When a memory instruction with LOCK prefix executes and if it encounters a page fault (#PF) the state of the CPU could potentially get corrupted.</dd>
> <dt>Implication:</dt><dd>Invalid CPU operation may occur for specific instruction sequences when using the LOCK prefix instruction if the instruction generates a page fault.</dd>
> <dt>Workaround:</dt><dd>Software should avoid using the LOCK prefix for instructions that may cause page fault (#PF).</dd>
> <dt>Status:</dt><dd>No Fix</dd>
> </dl>

userlandを作る際、`./build.sh` に `CPUFLAGS=-Wa,-momit-lock-prefix=yes` をつけてやれば回避できるはずです。

kernelは、（シングルプロセッサなので）`x86_patch()` で：
```
        if (!early && ncpu == 1) {
#ifndef LOCKDEBUG
                /*
                 * Uniprocessor: kill LOCK prefixes.
                 */
                x86_hotpatch(HP_NAME_NOLOCK, 0);
#endif
        }
```
しているおかげで回避できています。

（userlandを共有できないものをNetBSD/i386と名乗るのはよろしくない気もするので、NetBSD/quarkとでもするべきなんですかね。）
