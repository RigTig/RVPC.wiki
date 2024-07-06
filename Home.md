Welcome to the RVPC wiki!

# Notes
CH32V003J4M6(SOP8)
ISA: RV32EC_Zicsr
The WCH documentaion only refers to RV32EC, but the chip does have the CSR instructions (as expected).
 
## Registers
Register  | ABI         | Use by convention                     | Preserved?
:-------- | :---------- | :---------------                      | ------
x0        | zero        | hardwired to 0, ignores writes        | _n/a_
x1        | ra          | return address for jumps              | no
x2        | sp          | stack pointer                         | yes
x3        | gp          | global pointer                        | _n/a_
x4        | tp          | thread pointer                        | _n/a_
x5        | t0          | temporary register 0                  | no
x6        | t1          | temporary register 1                  | no
x7        | t2          | temporary register 2                  | no
x8        | s0 _or_ fp  | saved register 0 _or_ frame pointer   | yes
x9        | s1          | saved register 1                      | yes
x10       | a0          | return value _or_ function argument 0 | no
x11       | a1          | return value _or_ function argument 1 | no
x12       | a2          | function argument 2                   | no
x13       | a3          | function argument 3                   | no
x14       | a4          | function argument 4                   | no
x15       | a5          | function argument 5                   | no

## Pins
Pin | MCU use               | 
:-- | :-------------------- |
1   | PD6\T2CH3_3\VSync     |
2   | VSS                   |
3   | PA2\KBD_DAT           |
4   | VDD                   |
5   | PC1\T2CH4_1\HSync     |
6   | PC2\T2CH2_1\Video_Out |
7   | PC4\T1CH4_2\Audio     |
8   | PD1\SWIO\KBD_CLK      |
    | PGM/DBG1              |

## VGA
### Basic Timing
Basic specification is 640x480 at 60Hz.
#### Vertical Timings
At 60 Hz, each frame takes 16.7mS                                   @25.172MHz
    Active Lines         480  = 15.238095238ms  15,250,000uS        15.253mS
    Front Porch           10  = 0.317460317ms                       0.318
    Sync Width             2  = 0.063492063ms   @15,700nS-15,764nS  0.0636
    Back Porch            33  = 1.047619048ms                       1.049
    Blanking Total        45  = 1.428571429ms
    Total Lines          525  = 16.666666667ms 16,784,000uS         16.683

Vertical sync is 60Hz for 63.492ns                                  60Hz

#### Horizontal Timings
Each line is 31.746031746nS                    @
    Active Pixels        640 = 25.396825397ns  25.170ns             25.422uS
    Front Porch           16 = 0.634920635ns                        0.636uS
    Sync Width            96 = 3.80952381ns                         3.813uS
    Back Porch            48 = 1.904761905ns                        1.907uS
    Blanking Total       160 = 6.349206349ns   6.60ns
    Total Pixels         800 = 31.746031746ns  31.770ns             31.778uS

Horizontal sync is 31.500kHz                                        31.469kHz

#### Pixel Timings
Pixel rate is 25200000Hz (25.2MHz)


### Design choices
We are not using colour. Neither do we care about square pixels, since we are not doing graphics. I suspect that VGA display implementations were originally primarily analog rather than digital, with some details fixed by hardware constraints (e.g. phosphor placement on the CRT screen). I guess that getting the periodicity right for frame rate and line rate are key to getting a stable image on the screen, and I just hope that the line scan is just an analog voltage variation. For example, an all-black image has all three VGA colour signals at zero volts for the whole time, so there is no timing signal in the video itself.
So, let's assume that the timings for lines and frames are as calculated above, and just the pixel timing is slightly longer.
CH32 runs at 48MHz on HCLK (unless use AHB prescaler), which is CK_INT for TIM2.
So, let's use TIM2 prescaler to have CK_CNT running at 24 MHz.
At 24MHz, active pixels have to be <= 609.523809524, which is 7.619047619 pixels per character for 80 ch / line.
So, has to be 7 pixels per character for width. 

For height:
 * 480 scan lines with 30 character lines means 16 scan lines per character
 * 480 scan lines with 40 character lines means 12 scan lines per character
 * 480 scan lines with 60 character lines means 8 scan lines per character

I suspect that 7x16 characters look a bit skinny, and 7x8 characters might be a bit too odd-looking for lowercase letters. So, let's choose 7x12 characters and see how it looks.

#### VSync

Back Porch            33  = 1.047619048ms  RGB 0; VSync active High
> RGB 0 to active
Active Lines         480  = 15.238095238ms VSync active High
> RGB active to 0
Front Porch           10  = 0.317460317ms  RGB 0; VSync active High
> VSync H to L
Sync Width             2  = 0.063492063ms  RGB 0; VSync low
> VSync L to H

#### HSync

Back Porch            48 = 1.904761905uS  RGB 0; HSync active high
> RGB 0 to active
Active Pixels        640 = 25.396825397uS RGB vary between 0 to 0.7V for intensity; HSync active high; 
> RGB active to 0
Front Porch           16 = 0.634920635uS  RGB 0; HSync active high
> HSync H to L
Sync Width            96 = 3.80952381uS   RGB 0; HSync low
> HSync L to H




#### RAM for video buffer
40 lines of characters with 80 characters per line means 3200 characters per screen (or frame). But we only have 2K of RAM, and we'll certainly need some RAM for other purposes. So, let's start by cutting both the number of character lines and the line length. 20 lines of 40 characters is enough for monitoring and even for assembler coding, so aim for that for now. Even that uses 800 bytes for the video character buffer. 

#### Notes to think about
turbovega — 17jun2024 at 8:59 PM
I infer that you're assuming using 8 bits per character, which is not always necessary, depending on what the app is trying to do. For example, if only 64 unique characters are needed, then you can use 25% less RAM to hold the characters. As mentioned above, you can also treat the array as sparse rather than full, albeit with the issue that writing and reading the array elements takes more instructions. You could even use different character sets per line, with less than 256 unique characters in each set. I'm only suggesting to think outside the box. Maybe something will click.

### Implementation
#### Enabling Timer
The three VGA signals (Video-Out, HSync, and VSync) are all connected to TIM2 timer.
So, use internal clock (CK_INT) as primary. Note that can tune system timing using HSITRIM in Clock Control Register (RCC_CTLR[7:3]) which adjusts the internal high-speed clock (24MHz) by about 60KHz per step. A diagram indicates maximum clock of 48MHz on the HCLK, which is default with 24MHz in HSI RC with frequency doubler to get PLLSRC, then SYSCLK, then AHB prescaler with default frequency division by 1.
TIM2RST in APB1 Peripheral Reset Register (RCC_APB1PRSTR[0]) can reset the TIM2 to its initial state.
TIM2EN in APB1 Peripheral Clock Enable Register at offset address: 0x1C (RCC_APB1PCENR[0]) needs to be set to 1 so can use TIM2.
2ck: what to do to expose alternative use of output pins.

#### Enabling DMA
DMA1EN in AHB Peripheral Clock Enable Register at offset address: 0x14 (RCC_AHBPCENR[0]) needs to be set to 1 so can use DMA.


#### Channel Setup
For VSync, need single pulse at 60 Hz, so ATRLR = 24000000/60 = 400000, but is only 16 bits (65536), and R16_TIM2_CH3CVR a bit smaller.
For HSync, need single pulse at 60*525 Hz, so ATRLR = 24000000/31500 = 761.904761905, but is not integer, and R16_TIM2_CH4CVR a bit smaller.
For video, potentially need bit flip at 24MHz, so can need UEV every TIM2 cycle, which may be possible using DMA, but cannot compare to CNT > 65535!
So, cannot do both video and VSync since not enough counter range. Doing video using timer is a kludge at best and may not even work at all, so focus on timer doing both syncs.
Maximum counter is 65535, so maximum TIM2 input frequency is 60*65535 = 3932100, which requires prescale of at least 12.207217517 (48MHz/3932100). So, set R16_TIM2_PSC to 12, which divides by 13. 48MHz/13 = 3692307.692307692 Hz at CK_INT (with subsequent calculations just using the integer value, truncated). Note that setting PSC field does not take effect in real time, but is updated to the internal register after an update event (requiring setting the UG bit to initialize all registers before the core counter starts counting).
The UG bit is in TIM2 Event Generation Register (TIM2_SWEVGR) at offset address: 0x14, bit 0.
With CK_INT at 3692307 Hz:
* For HSync, need single pulse at 60*525 Hz, so ATRLR = 3692307/31500 = 118 (rounded up to integer from 117.216095238). HSync is 31290.737288136 Hz.
* For VSync to stay synchronised with HSync, ATRLR = 118 * 525 = 61950, so frame rate is 59.601404358 Hz.

For Sync, easier to generate pulse at start or end of period; we'll choose end and see if that causes any complications.
* For HSync, pulse is 3.80952381 ns = 3.80952381 * 10^-6 * 31290.737288136 cycles = 0.119202808731607

### New idea
turbovega — 2024jun22 at 12:04 AM
Here is the theory. It would take researching the doc(s) to see whether it's feasible. We use one timer channel to run HS, and when it resets to zero (after a full line of pixels, including blanking area), we trigger another timer channel that counts scan lines. The latter will control VS. I have not fully researched this. Just a theory.
turbovega — 2024jun22 at 12:14 AM
Rather than using the timer channels to output directly to the GPIO port, use DMA, and when VS changes, alter the pointer to the source data (which is in flash).
#### Replace timer channels output directly with DMA to the GPIO port
There's no bit-masking in DMA transfer, and a byte is the minimum-sized chunk. So, we have to hit the whole port. Now, PC1=HSync and PC2=video, so can set/clear both bits with every DMA transfer. Port PC also has our audio line, but we'll choose to ignore it for the time being, and see how far we get with VGA.
We assume that DMA is clocked at 48MHz and runs in circular mode.
[Circular mode
Setting CIRC position 1 of the DMA_CFGRx register enables the cyclic mode function for channel data transfers. In cyclic mode, when the number of data transfers becomes 0, the contents of the DMA_CNTRx register are automatically reloaded to its initial value, and the internal peripheral and memory address registers are reloaded to the initial address values set by the DMA_PADDRx and DMA_MADDRx registers, and DMA operation will continue until the channel is turned off or the DMA mode is turned off.]
So, how many bytes needed for a whole scan line? Time for a whole scan line is about 31.770us, so clocks per whole scan line is 48*10^6*31.77*10^-6 = 1524.96, say 1524. So need 1524 bytes, which must be consecutive and some need to change every active scan line (by an asynchronous process), so must be in RAM.
Whilst there is a high RAM usage, there is enough RAM to get VGA working.
TIM2 can then just do the VSync, just making sure stays in sync with HSync.
This looks like a workable plan. Not efficient yet, but we want effective for a first pass.

#### Pseudocode
 * initialise memory for DMA to drive port PC
PCBYTES[0:1523] # allocate 1524 bytes in RAM
 * Default all bytes in PCBYTES to 0b010 (HSync hi, video lo)
PCBYTES[31:213] = 0b000 # Setup HSync pulse (lo) for 3.813uS (=183.024 at 48MHz, say 183) after 0.636us (=30.528, say 31)
PCBYTES[305:1523] = 0b110 # white video in bit 2, starting after 0.636+3.813+1.907uS (=305.088, say 305) to end 
 * => 1219 active video bits to set every scan line! So what happens if update is too slow? 

 * enable GPIO peripheral so port PC works
set IOPCEN in APB2 Peripheral Clock Enable Register (RCC_APB2PCENR[4]) at offset address: 0x18 PC port module clock enable bit
R32_GPIOC_CFGLR (@0x40011000) = 0x44444334 # PC1&2 Output mode, maximum speed 50MHz, push-pull
IOPCRST in APB2 Peripheral Reset Register (RCC_APB2PRSTR[4]) at offset address: 0x0C is PC port module reset control

 * enable DMA peripheral
DMA1EN in AHB Peripheral Clock Enable Register (RCC_AHBPCENR[0]) at offset address: 0x14 set so Module clock is on
 #*choose highest priority DMA since time critical => CH1
 * config:
 * 0 EN = 0b1, Channel on
 * 1 TCIE = 0b1, Enable the transmission completion interrupt
 * 2 HTIE = 0b0, Disable the transmission over half interrupt
 * 3 TEIE = 0b0, Disable transmission error interrupt
 * 4 DIR = 0b1, Read from memory
 * 5 CIRC = 0b1, Enables cyclic operation
 * 6 PINC = 0b0, Peripheral address remains unchanged operation
 * 7 MINC = 0b1, Enable incremental memory address increment operation
 * 9:8 PSIZE = 0b10 Peripheral address data width 32 bits (with top 24 bits RO)
 * 11:10 MSIZE = 0b00 Memory address data width 8 bits
 * 13:12 PL = 0b11, Channel priority setting Very high
 * 14 MEM2MEM = 0b0, Disable memory-to-memory data transfer mode
R32_DMA_CFGR1 (@0x40020008) = 0b01100101011001
R32_DMA_PADDR1 (@0x40020010) = R32_GPIOC_OUTDR (@0x4001100C)
R32_DMA_MADDR1 (@0x40020014) = addr of PCBYTES
R32_DMA_CNTR1 (@0x4002000C) = 1524 # bus cycles per whole VGA scan line

### OH NO
I've just read a comment in dma_gpio.c of ch32v003fun that DMA output via GPIO is limited to ~2.2MHz, with tests showing 2MHz is stable.  That means my current plan is doomed; just not fast enough for VGA video bits! Back to the drawing board, so looking now for more ideas.

### Version of MCU
In the RVPC I have, the architecture number register (marchid) at CSR address 0xF12 has value 0xDC68D841, which corresponds to WCH-V2A. (See QingKeV2 Microprocessor Manual V1.0 for more details).

### Nuvver new idea
turbovega — 2024jun29 at 11:02 PM
After some digging, I think I've found what might work. The normal 640x480 25.175Mhz VGA signals do not fit well with a 48MHz master clock; however, VGA can be produced with a 36MHz clock, too. And I see 2 possibilities, each of which could be done cleanly (i.e., generating HS and VS signals in hardware) using PWM, without interrupts for those signals. We may still need interrupts just to keep the pixel data generation synchronized to the start of the frame/line. Anyway, please check my research to see if it makes sense to use a 6MHz clock (i.e., 48MHz prescaled by 8) for those signals. This keeps the tick counts under 65535 (for 16-bit counter registers).

turbovega — 2024jun29 at 11:12 PM
With the 640x480 choice, we can always reduce visible pixel output to 320x240, just by writing the pixel data output 1/2 as fast (or 1/4?). With the 800x600 choice, doing so would yield 400x300 pixels
### timer check
Using 6MHz timer input, target for 640x480 at 85MHzm, calculate signal duration and compare to Javier Valcarce's Homepage = VGA Video Signal Format and Timing Specifications (http://www.javiervalcarce.eu/html/vga-signal-format-timming-specs-en.html)
hactive 80  clk = 13.333333333uS                D= 17.778uS
hfp     4   clk =  0.666666667uS                E = 1.558uS
hs      6   clk =  1.000000000uS                B = 1.556uS
hbp     14  clk =  2.333333333uS                C = 2.222uS
htotal  104 clk = 17.333333333uS = 57692.3Hz    A = 23.111mS, F_HSYNC = 46.875kHZ
vactive     480 lines = 8320uS                  R = 11.093mS
vfp         1   line  = 17.33uS                 Q = 0.578mS
vs          3   lines = 52.00uS                 P = 0.671mS
vbp         25  lines = 433.33uS                S = 0.023mS
vtotal      509 lines = 8822.66uS = 113.3Hz     O = 11.764mS, F_VSYNC = 85.008Hz

The three shortest time intervals according to Javier are the 3 parts of horizontal blanking (hs = B = 1.556uS, hfp = E = 1.558uS, hbp = C = 2.222uS). The first two are near enough the same (say, 1.557+-0.001uS), with the third being about 143% bigger. The longest interval is vtotal (O = 11.764mS). So, the ratio of the longest interval to the shortest is about 7556:1. The maximum of the 16-bit counter is 65535, so the scaling has to be such that the minimum interval is less than 65535/7556 = 8.674 clock cycles to prevent the biggest time interval being too many clock cycles to fit in the 16-bit timer.
1.557uS = 74.736 cycles at 48MHz = 9.342 at 6Mhz = 4.671 at 3MHz
11.764mS = 564672 cycles at 48MHz = 70584 at 6Mhz = 35292 at 3MHz

### timer recalculations
 uS = count / MHz => count = uS * MHz = ms * 1000 * MHz
#### VSync
Front Porch           0.3175ms = 1905       RGB 0; VSync active High
Sync Width            0.0635ms = 381        RGB 0; VSync low
Back Porch            1.047667ms = 6286     RGB 0; VSync active High
Active Lines          15.238167ms = 91429   VSync active High
total                 16.666834ms = 100001 = 60.00Mhz
Target Total            16.683ms = 100098 = 59.95Hz

#### HSync
Front Porch           0.666666667uS = 4     RGB 0; HSync active high
Sync Width            3.833333333uS = 23    RGB 0; HSync low
Back Porch            1.833333333uS = 11    RGB 0; HSync active high
Active Pixels         25.333333333uS = 152  RGB vary between 0 to 0.7V for intensity; HSync active high; 
total                 31.666666666 = 190
Target total                31.778uS = 191

### After some testing
(rigtig 2024jul04@10:04) I've been experimenting with DMA and it does not quite work as I expected. What I wanted is a free-running DMA load of the port C output register to drive the video line and then to use timer(s) to count for VSync, etc. Memory-to-memory (MEM2MEM = 0b1) is initiated as soon as EN is set, but cannot support cyclic operation (so CIRC = 0b0). Of course, can use interrupt at end of scan line to retrigger, but timing is then unknown (and may not be reproducible, anyway). Setting peripheral operation (MEM2MEM = 0b0) requires setting up a trigger from that peripheral, as shown in Figure 8-1 DMA1 request image (in CH32V003 Reference Manual) and there is no software trigger. And, when DMA is streaming to port C output register, it seems that the systick slows significantly. Still exploring that. @turbovega , have you got any code for timers to produce HSync and VSync, yet?

### instruction timing
This loop takes 9 cycles, which I guess is 1 for each half-word (2 for each 32-bit instruction and 1 for 16-bit - addi).
9:
    lw t0, 0(a0)                    # t0 = systick counter
 80000d0:	00052283          	lw	t0,0(a0) # e000f000 <STK_CMPR+0xfffffff0>
    add t2, a4, a2                  # t2 = current entry address
 80000d4:	00c703b3          	add	t2,a4,a2
    sh t0, 0(t2)                    # store lo16 of systick
 80000d8:	00539023          	sh	t0,0(t2)
    addi a4, a4, 2                  # increment current entry pointer by a half-word
 80000dc:	0709                	addi	a4,a4,2
    blt a4, a3, 9b                  # if not over the end, around again
 80000de:	fed749e3          	blt	a4,a3,80000d0 <Init+0xd0>

### github setup
echo "# RVPC" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/RigTig/RVPC.git
git push -u origin main
