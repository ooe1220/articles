# 初めに

筆者は最近AMI BIOSのソースコードを読んでいます。
流出したものではなく、過去にAMIが承認して本の付録として公開されたものです。

> ISBN 9787900635754 - BIOS研发技术剖析 (陈文钦) 

<img width="1080" height="2388" alt="9c680956d30c08" src="https://github.com/user-attachments/assets/978e15b8-4dae-4701-974a-daee2077f10d" />



CPUのPOST(診断)処理を読んでいると、CyrixのCPUかどうかを判定している処理を見つけて興味を惹かれました・
x86系のCPUにはcpuidという命令がありCPUの情報を取得することが出来ましたが、486時代の途中から対応したもので対応していないものあります。

筆者もよくは知らないのですが、Cyrixとは昔存在したINTELでもAMDでもないx86のCPUです。

BIOSの中ではCPUID命令があるかを判定し、ない場合は別の方法で判定する処理を行っています。具体的な内容は以下の通りです。

```
① CPUID 命令が使えるか確認
   │
   └─ No（CPUID 命令自体が使えない、またはオフ）
        → ② 5/2 テスト（CheckCxTI）
           ├─ フラグ変化あり → Not Cyrix
           └─ フラグ変化なし → Cyrix/TI 候補
                → ③ ReadDIR（DIR0/DIR1 Inquiry）
                   ├─ FFFFh → 古い Cyrix 確定
                   ├─ DIR1 bit7 = 0 → Cyrix
                   └─ DIR1 bit7 = 1 → TI
```

CPUIDが使える場合は簡単に判定できるので、今回はCPUIDが存在しない世代のCPUでどうやってCYRIXか否かを判定しているかを追います。


# データシート

まずはCYRIXのデータシートを読みます。
この資料にはどうやってCYRIXかどうかを判定するかが記載されています。

## ②段階目(①段階目は割愛)

https://datasheets.chipdb.org/Cyrix/112ap.pdf

公式では「CPUIDか使えるか→DIV(除算命令)を使った際のフラグ変化でIntelを省く→DIRに対応しているかどうかで判定」という手順になっています。
CPUIDが使える場合はIntelやAMDと同じなので今回は深追いしません。


> 3.4.1 5/2 Test
> After making sure that the CPU does not support CPUID, the 5/2 Test is performed.  This test will determine if 
> the processor is a Cyrix device.  The test consists of a simple division and status check of the Flags register.  Soft
> ware that does not first check for CPUID may report a Cyrix CPU when one is not present.  
> The 5/2 test checks the state of the undefined flags following execution of the divide instruction that performs 5 
> by 2  division.  The undefined flags in a Cyrix processor remain unchanged following this particular divide oper
> ation.  Other vendor's processors will modify some of the undefined flags.
> 5/2 Test Sample Code:

日本語機械翻訳:

> 3.4.1 5/2テスト
> CPUがCPUIDをサポートしていないことを確認した後、5/2テストを実行します。このテストは、プロセッサがCyrix製のデバイスかどうかを判定するものです。このテストは、単純な除算とフラグレジスタの状態チェックで構成されます。まずCPUIDのチェックを行わないソフトウェアは、Cyrix製CPUが存在しない場合でも、Cyrix製CPUが存在すると誤って報告する可能性があります。
> 5/2テストは、5を2で割る除算命令を実行した後の、未定義フラグの状態をチェックします。Cyrix製プロセッサでは、この特定の除算操作の後でも、未定義フラグは変化しません。他社製プロセッサでは、未定義フラグの一部が変更されます。

```
xor   ax, ax            ; clear ax
sahf                    ; clear flags, bit 1 is always 1 in flags
mov   ax, 5             ; move 5 into the dividend
mov   bx, 2             ; move 2 into the divisor
div   bl                ; do an operation that does not change flags
lahf                    ; get flags
cmp   ah, 2             ; check for change in flags
jne   not_cyrix         ; flags changed, not a Cyrix CPU
```

## ③段階目

> 3.4.2 DIR0, DIR1 Inquiry
> After determining that a Cyrix processor without CPUID exists, its Device ID Registers (DIR) can be read to 
> identify the Cyrix processor type. The Device ID Registers are located using register indexes FEh and FFh. 
> Access to these registers is achieved by writing the index of the register to I/O port 22h. I/O port 23h is then 
> used for data transfer. Each port 23h data transfer must be preceded by a port 22h-register index selection; oth
> erwise the second and later port 23h operations are directed off-chip and produce external I/O cycles.   
> The Tables 14 and 15 describe the bit definitions for the DIR0 and DIR1 Registers.

日本語機械翻訳:

> 3.4.2 DIR0、DIR1の照会（インクエリ）
> CPUIDを持たないCyrixプロセッサが存在することを特定した後、そのデバイスIDレジスタ（DIR）を読み取ることで、Cyrixプロセッサの種類を識別できます。デバイスIDレジスタは、レジスタインデックスFEhおよびFFhを使用してアクセスします。これらのレジスタへのアクセスは、レジスタのインデックスをI/Oポート22hに書き込むことで行われます。その後、I/Oポート23hがデータ転送に使用されます。ポート23hでの各データ転送の前には、必ずポート22hでレジスタインデックスを選択する必要があります。そうしない場合、2回目以降のポート23h操作はチップ外に向けられ、外部I/Oサイクルが発生します。
> 表14および表15は、DIR0およびDIR1レジスタのビット定義を示しています。


# AMIBIOSの実装


CPUPOSTの内、CyrixのCPU判定に関する部分を抜萃しました。

```\627.10\SIS530\CPU\POSTCPU.ASM

;�����������������������������������������������������������������������������;

Public			Vendor_Check_Procs
Public			Vendor_Check_Procs_End
Vendor_Check_Procs	label	byte

if (CPU_CYRIX)
VNDRCHKSTRUC	{ offset CheckCyrix, Cyrix }
elseif (CPU_SGS)
VNDRCHKSTRUC	{ offset CheckCyrix, SGSTh }
endif
VNDRCHKSTRUC	{ offset CheckTI, TI }
VNDRCHKSTRUC	{ offset CheckIBM, IBM }

Vendor_Check_Procs_End	label	byte

if (CPU_Cyrix) or (CPU_TI) or (CPU_IBM) or (CPU_SGS)
;�����������������������������������������������������������������������������;
CheckCxTI:
	mov	ecx,edx
	mov	bx,ax			; Save ResetID
	xor	ax,ax
	sahf				; Clear FLAG
	mov	al,5 ; ここは公式の見本と違い、レジスタを一つで済ませています
	div	al			; For Cyrix, should not change FLAG
	lahf
	cmp	ah,2			; Bit 1 is always set in FLAG
	mov	ax,bx			; Restore AX
	jnz	ret_cc			; Not a Cyrix CPU
ret_cc:
	mov	edx,ecx
	ret

;�����������������������������������������������������������������������������;

ReadDIR:
	pushf
	cli
	mov	al,0ffh			; DIR1 register index
	call	read_ccrreg		; AL = DIR1 value
	mov	ah,al
	mov	al,0feh			; DIR0 register index
	call	read_ccrreg		; AL = DIR0 value
	popf
	ret
;---------------------------------------;
read_ccrreg:
	out	22h,al			; Write index
	jcxz	$+2    ; NOP相当でしょうか？どういう意図かは気になります。
	jcxz	$+2
	in	al,23h			; AL = reg value
	ret

;�����������������������������������������������������������������������������;

Public			CheckCyrix
CheckCyrix:

;  �����������������������������������������������������Ŀ
;  � This routine checks whether the CPU is Cyrix	 �
;  � or not.						 �
;  � Input   : DX = ResetID (from MinCPUInfo)		 �
;  � Output  : ZF = 0 (JNZ) : Not a Cyrix CPU		 �
;  �	       ZF = 1 (JZ)  : Cyrix CPU 		 �
;  � stack available					 �
;  � Reg destroyed : BX, DO NOT DESTROY EAX, EDX, SI	 �
;  �������������������������������������������������������


	call	CheckCxTI		; ZF = 1 (JZ): Cyrix or TI CPU
	jnz	ret_chkcx		; No.. this is not a Cyrix CPU
	call	ReadDIR			; AL = DIR0, AH = DIR1
	cmp	ax,0ffffh		; DIR not supported ?
	jz	ret_chkcx		; Yes.. must be cyrix
	test	ah,10000000b		; Set ZF according to TI bit
ret_chkcx:
	ret

;�����������������������������������������������������������������������������;

else;  if (CPU_Cyrix) or (CPU_TI) or (CPU_IBM) or (CPU_SGS)

Public			CheckCyrix
CheckCyrix:
	or	sp,sp
	ret

endif;	if (CPU_Cyrix) or (CPU_TI) or (CPU_IBM) or (CPU_SGS)

```


# 検証

流石に検証の為だけにこんな古いCPUのパソコンを用意する訳にも行かないので86BOXというソフトを使います。


# 検証用コード

検証をしやすくする為に筆者が書き直したものです。


```bash
asm -f bin boot.asm -o boot.img
```

```boot.asm
BITS 16
ORG 0x7C00

start:

    jmp 0x0000:real_start ; 0x07C0:0x0000とするBIOS対策
real_start:

    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7C00

    mov ah, 0x00
    mov al, 0x03
    int 0x10

    xor   ax, ax            ; clear ax
    sahf                    ; clear flags, bit 1 is always 1 in flags
    mov   ax, 5             ; move 5 into the dividend
    mov   bx, 2             ; move 2 into the divisor
    div   bl                ; do an operation that does not change flags
    lahf                    ; get flags
    cmp   ah, 2             ; check for change in flags
    jne   not_cyrix         ; flags changed, not a Cyrix CPU

    call	ReadDIR			; AL = DIR0, AH = DIR1
    cmp	ax,0ffffh		; DIR not supported ?
    jz	not_cyrix  ; CYRIXでなければ跳ぶ

    mov si, cyrix_msg
    call print_string

    jmp done

done:
    cli
    hlt
    jmp done

read_ccrreg:
	out	22h,al			; Write index
	jcxz	$+2
	jcxz	$+2
	in	al,23h			; AL = reg value
	ret

ReadDIR:
	pushf
	cli
	mov	al,0ffh			; DIR1 register index
	call	read_ccrreg		; AL = DIR1 value
	mov	ah,al
	mov	al,0feh			; DIR0 register index
	call	read_ccrreg		; AL = DIR0 value
	popf
	ret

not_cyrix:
    mov si, not_cyrix_msg
    call print_string

print_string:
    lodsb
    or al, al
    jz .done
    mov ah, 0x0E
    int 0x10
    jmp print_string
.done:
    ret

cyrix_msg  db "cyrix", 13, 10, 0
not_cyrix_msg   db "not_cyrix", 13, 10, 0

times 510-($-$$) db 0
dw 0xAA55

times 0x1000000 db 0
```

# Cyrix

<img width="960" height="527" alt="8eeb244553587" src="https://github.com/user-attachments/assets/b8d838d0-1293-43d9-a769-6743dc488c97" />
<img width="724" height="518" alt="f3a635c3a8fe18" src="https://github.com/user-attachments/assets/6121fa2c-5a31-4506-bed3-8c5538870bab" />

# AMD

<img width="960" height="527" alt="f8126806df45c8" src="https://github.com/user-attachments/assets/dd801635-0b1e-4ae3-b0c1-48e3f88033b3" />
<img width="724" height="518" alt="4e1e6df0e4016" src="https://github.com/user-attachments/assets/1d6ac90e-924d-45d0-849f-da31f4f7f991" />



