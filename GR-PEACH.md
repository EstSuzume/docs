# NetBSD/evbarm for GR-PEACH（非公式）

NetBSD/evbarmをGR-PEACHに移植したものです。
一応動きましたが、upstreamに上げるには微妙な箇所が多数あります。

以下、一度は動作確認してありますが、ヒント程度だと思ってください。

## 概要

GR-PEACHはMbed対応ボードで、PCとUSBで接続するとUSBドライブ (MBED) とUSBシリアルに見えます。
そして、このドライブにバイナリファイルを書き込むと、それがフラッシュメモリに書き込まれ、リセット (RST) ボタンを押すか電源を入れなおすと実行する仕組みが備わっています (DAPLink)。

この仕組みを利用して、U-Bootと圧縮したNetBSDカーネルを一体化したバイナリを書き込み、USBシリアルをコンソールとして使うことによって、比較的手軽にNetBSDの起動までを試すことができるようにしたものです。rootファイルシステムはSDカードにある前提になっています。

## DAPLink

GR-PEACHのフラッシュメモリは8MBあるので、u-bootとNetBSDカーネルを入れることは可能ですが、古いDAPLinkは容量に制限があったり、比較的新しいDAPLinkはファイルを読み込まないバグがあったりするので、修正したDAPLinkを用意してあります。

```
git clone https://github.com/EstSuzume/DAPLink
cd DAPLink
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

progen generate -t make_gcc_arm

cd projectfiles/make_gcc_arm/lpc11u35_gr_peach_if
gmake
```

GR-PEACHをRSTボタンを押した状態で起動すると、MBEDではなくCRP DISABLEDというドライブが現れます。これはDAPLink側のファームウェアの更新モードなので、元からあるfirmware.binを削除して、新しい `lpc11u35_gr_peach_if_crc.bin` を書き込みます。

CRP DISABLEDにならない場合は、元から入ってるファームウェアがバグ入りの可能性があります。また、このファームウェア自体がうまく動かなかった場合など、どうにもならないときは、RSTボタンの裏あたりにあるJP2ジャンパをショートさせながら起動すると、再度ファームウェア書き直しができます。

## U-Boot

U-Bootは標準でGR-PEACHに対応していますが、DAPLinkでの書き込みには対応しておらず、フラッシュに直接書き込む必要があります。なので、DAPLink対応の改造したものを用意してあります。

```
git clone https://github.com/EstSuzume/u-boot
mkdir u-boot-obj
gmake -C u-boot O=u-boot-obj CROSS_COMPILE=-arm-none-eabi- grpeach_netbsd_defconfig
gmake -C u-boot O=u-boot-obj CROSS_COMPILE=-arm-none-eabi- -j8

UBOOT=/tmp/u-boot-gr_peach.bin
cp u-boot-obj/u-boot.bin ${UBOOT}
```

u-boot.binのサイズが1,000,000バイト近かったり超えていたら失敗です。正確には 0xf0000 バイトまで。バイナリの先頭が XX F0 9F E5 になっているのを確認できればなお良し。

## NetBSD

NetBSDを普通にビルドする。
シェル変数OBJ, TOOLS, RELEASEを適当に設定して、こんな感じで。

```
git clone https://github.com/EstSuzume/NetBSD-src
cd NetBSD-src
BUILD="./build.sh -U -u -j8 -m evbarm -a earmv7hf -O ${OBJ} -T ${TOOLS} -R ${RELEASE}
    -V MKGCCCMDS=no -V MKBINUTILS=no -V MKGDB=no -V MKX11=no -V MKCOMPAT=no
    -V MKDEBUG=no -V MKDEBUGLIB=no -V MKPROFILE=no -V MKATF=no -V MKLINT=no
    -V MKKMOD=no -V MKHTML=no"
${BUILD} tools
${BUILD} kernel=GR_PEACH
```

uImage形式のカーネル (`netbsd-GR_PEACH.ub`) を作る。
`KERNEL_PA=0x20100040` というのは、GR-PEACHのRAMの先頭 (0x2000 0000) から1MiB先の、さらに64バイト先。

```
osrelease=$(sh sys/conf/osrelease.sh)

KOBJ=${OBJ}/sys/arch/evbarm/compile/GR_PEACH
gzip -9nc ${KOBJ}/netbsd.img > ${KOBJ}/netbsd.img.gz

NETBSD_UB=/tmp/netbsd-GR_PEACH.ub
KERNEL_PA=0x20100040
${TOOLS}/bin/nbmkubootimage -A arm -O linux -T kernel -C gz -a ${KERNEL_PA} -e ${KERNEL_PA} -n "NetBSD/evbarm ${osrelease} for GR-PEACH" ${KOBJ}/netbsd.img.gz ${NETBSD_UB}
```

デバイスツリーバイナリ (DTB) も作る。

```
DTB=/tmp/r7s72100-gr-peach-netbsd.dtb
${TOOLS}/bin/nbmake-evbarm -C sys/dtb/arm/renesas obj
${TOOLS}/bin/nbmake-evbarm -C sys/dtb/arm/renesas dtb
cp ${OBJ}/sys/dtb/arm/renesas/r7s72100-gr-peach-netbsd.dtb ${DTB}
```

u-boot + dtb + netbsd (uImage) を合体させる。

| イメージ | 範囲 | サイズ |
| ---- | ---- | ----|
| u-boot | `0x000000-0x0effff` | `0xf0000` |
| dtb    | `0x0f0000-0x0fffff` | `0x10000` |
| netbsd | `0x100000-` | |

隙間は0xffで埋める。

何か専用のツールとかありそうだけど、わからなかった。

```
usize=$(wc -c < ${UBOOT})
dsize=$(wc -c < ${DTB})
# 本当はサイズが超過してないかチェックした方が良い
{
    cat ${UBOOT}
    head -c $((0xf0000 - usize)) /dev/zero | tr '\000' '\377'
    cat ${DTB}
    head -c $((0x10000 - dsize)) /dev/zero | tr '\000' '\377'
    cat ${NETBSD_UB}
} > gr-peach-flash.bin
```

出来上がった `gr-peach-flash.bin` をMBEDドライブに入れて、RST押せば起動するはず。コンソールはUSBシリアルでよくある115200bps/8bit/パリティnone。

なお、DAPLinkは遅いので、書き込みには数分かかります。
