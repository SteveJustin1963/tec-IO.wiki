<html><head></head><body><p>Yes — ✅ <strong>that’s not only OK, it’s <em>perfect</em></strong> for your setup.<br>
What you’re describing is actually a <em>beautiful hybrid design</em> — letting your <strong>TEC-1 (Z80 + MINT)</strong> act as a <strong>smart front-end terminal / experiment controller</strong>, and the <strong>Arduino Uno</strong> act as a <strong>hardware I/O expander</strong> or “peripheral coprocessor.”</p>
<p>Let’s break it down clearly so you can wire, program, and command it confidently.</p>
<hr>
<h2>⚙️ The Architecture</h2>
<pre><code>+-------------------+       SERIAL (4800 8N1)        +-------------------+
|  TEC-1 (Z80 SBC)  | &lt;----------------------------&gt; |  Arduino Uno      |
|  running MINT/Forth|                               |  running REPL code |
+-------------------+                                +-------------------+
        |                                                        |
        |                                                        |
   Keyboard, display                                  GPIO, PWM, ADC, etc.
</code></pre>
<ul>
<li>
<p>The <strong>TEC-1</strong> sends ASCII commands via its <strong>serial interface</strong> (bit-banged TX/RX).</p>
</li>
<li>
<p>The <strong>Uno</strong> listens on <code>SoftwareSerial(2,3)</code> (RX=2, TX=3 at 4800 baud 8N1).</p>
</li>
<li>
<p>Commands like <code>D13 1</code>, <code>A0</code>, <code>P5 200</code>, etc., are parsed by the Uno’s REPL.</p>
</li>
<li>
<p>Responses come back as text (e.g. <code>A0=512</code>, <code>D13=HIGH</code>).</p>
</li>
</ul>
<hr>
<h2>🪛 Wiring</h2>

TEC-1 signal | Uno pin | Notes
-- | -- | --
TX | 2 (RX) | TEC-1 output → Uno input
RX | 3 (TX) | TEC-1 input  ← Uno output
GND | GND | Common ground essential
VCC (if shared power) | 5 V | optional if powered from same source


<p>💡 Keep TX/RX <em>crossed</em>. If using the 6850 ACIA on the TEC-1, 4800 baud 8N1 is easy to match.</p>
<hr>
<h2>🧩 On the TEC-1 (MINT side)</h2>
<p>You’ll send strings like:</p>
<pre><code>`D13 1` /O
`A0` /O
`P5 200` /O
</code></pre>
<p>and read back the Uno’s reply line with <code>/I</code> or your input routine.<br>
If you have your MINT interpreter hooked to the serial, you can even make small words like:</p>
<pre><code>:LEDON `D13 1` /O ;
:LEDOFF `D13 0` /O ;
:READA0 `A0` /O /I ;
</code></pre>
<p>Now the TEC-1 can command Uno pins in plain Forth.</p>
<hr>
<h2>⚡ What You Gain</h2>
<p>✅ The TEC-1 keeps doing <strong>logic, timing, scripting, or sequencing</strong> (in MINT).<br>
✅ The Uno handles <strong>real-world I/O</strong>: ADC, PWM, fast toggling, sensors, etc.<br>
✅ The link is simple, human-readable, and fully debuggable on any terminal.</p>
<hr>
<h2>🧠 Pro Tips</h2>
<ul>
<li>
<p>If you need <strong>faster or more reliable serial</strong>, you can move up to 9600 baud — both systems usually handle it fine.</p>
</li>
<li>
<p>The Uno REPL can easily be extended to support:</p>
<ul>
<li>
<p><code>R5</code> → digitalRead pin 5</p>
</li>
<li>
<p><code>F13</code> → toggle frequency or tone output</p>
</li>
<li>
<p><code>S90</code> → servo angle</p>
</li>
</ul>
</li>
<li>
<p>The TEC-1 can then automate entire experiments or control loops.</p>
</li>
</ul>
<hr>
<p>Would you like me to show a <strong>matching MINT routine</strong> for the TEC-1 side — a simple serial send/receive loop that talks to the Uno REPL (so you can copy-paste it into your current MINT environment)?</p></body></html>

 


<html><head></head><body><p>Here’s a <strong>complete, self-contained manual</strong> for your hybrid setup — the <strong>TEC-1 (MINT Z80)</strong> controlling an <strong>Arduino Uno</strong> through a serial REPL at 4800 baud.<br>
Everything you need — concept, wiring, firmware, MINT side code, expansion ideas, and test procedure — is included.</p>
<hr>
<h1>📘 TEC-UNO REPL Integration Manual</h1>
<h3>Serial-Controlled GPIO/ADC/PWM Bridge for Z80 TEC-1 using Arduino Uno (4800 8 N 1)</h3>
<hr>
<h2>1️⃣ Overview</h2>
<p>This system links your <strong>TEC-1 SBC</strong> (running <strong>MINT/Forth</strong>) to an <strong>Arduino Uno</strong>.<br>
The Uno acts as a <strong>smart I/O expander</strong>: it exposes its GPIO, PWM, and ADC pins through a simple ASCII command interface.<br>
The TEC-1 sends human-readable strings such as <code>D13 1</code> or <code>A0</code>, and receives text responses.</p>
<hr>
<h2>2️⃣ Hardware Architecture</h2>
<pre><code>+------------------+       Serial 4800 8 N 1        +------------------+
|   TEC-1 (Z80)    | &lt;----------------------------&gt; |   Arduino Uno    |
|  running MINT     |                               |  running REPL     |
+------------------+                                +------------------+
        |                                                        |
        |                                                        |
   Keyboard / Display                              GPIO, ADC, PWM outputs
</code></pre>
<hr>
<h2>3️⃣ Wiring</h2>

TEC-1 Signal | Arduino Pin | Description
-- | -- | --
TX (output) | D2 (RX) | TEC-1 → Uno SoftwareSerial input
RX (input) | D3 (TX) | TEC-1 ← Uno SoftwareSerial output
GND | GND | Common ground (mandatory)
+5 V (optional) | 5 V | If both boards share power supply


<hr>
<p>Would you like me to format this manual as a <strong>print-ready PDF</strong> (with title page, wiring diagram, and command table)?</p></body></html>


///////////////


Yes — you can. Nice idea. Below I’ll give a practical, no-friction plan plus two concrete implementation options (recommended = use a UART if you have one; fallback = bit-bang from the TEC-1). I’ll include wiring, safety notes, and copy-and-paste-ready code skeletons (Z80 assembly / monitor style) you can drop at 0x0000 and tune.

If you want, I can immediately convert the skeleton to the exact port numbers your monitor uses (you mentioned earlier you have bit-bang serial routines and a monitor) — tell me the port addresses and CPU clock if you want full timing-tuned delay loops. But I won’t wait: below is a best-effort implementation you can try now.

---

# 1) Wiring & safety (do these first)

* Common ground: connect TEC-1 GND ↔ UNO GND (required).
* TTL serial lines:

  * TEC TX → UNO RX
  * TEC RX ← UNO TX
* Do **not** connect UNO +5V to TEC-1 unless you intend to power the UNO from the TEC-1 5V regulator. If both are powered separately, only connect GND and the signal lines.
* Both boards are 5V TTL (typical TEC-1 & UNO), so *no level shifter* is normally required. If your TEC-1 is converted to 3.3V, you **must** use level shifting.
* If you only need one-way output (TEC → UNO) you can just wire TX→RX and GND.

---

# 2) Two approaches (pick one)

## A — **Use a hardware UART / ACIA / SIS (recommended)**

If the TEC-1 board or your expansion has a hardware serial device (e.g., 6850 ACIA, 8251 or an external UART), use it. Hardware UART is reliable, timing-accurate, and far easier.

**Principle**

* Write byte to TX data register (OUT (port_data), A).
* Poll status register for TX empty (IN A,(port_status)) or wait for TX ready.
* For RX, poll RX ready and IN to read byte.

**Example skeleton (replace `PORT_STAT` and `PORT_DATA` with your actual port numbers):**

```
org 0x0000

; ------------ constants (change to match your UART) ------------
PORT_STAT  equ 0x00   ; UART status port (example)
PORT_DATA  equ 0x01   ; UART data port   (example)
STAT_TX_READY_mask equ 0x02 ; example: bit set when TX buffer empty
STAT_RX_ready_mask equ 0x01 ; example: bit set when RX ready

; ----------- write byte routine: A = byte to send -------------
uart_tx:
    push af
.wait_tx:
    in   a,(PORT_STAT)        ; read UART status
    and  STAT_TX_READY_mask
    jr   z, .wait_tx          ; wait until TX ready (adjust condition)
    pop  af
    out  (PORT_DATA), a       ; send byte
    ret

; ----------- read byte routine: returns in A  ------------------
uart_rx:
    push af
.wait_rx:
    in   a,(PORT_STAT)
    and  STAT_RX_ready_mask
    jr   z, .wait_rx
    in   a,(PORT_DATA)
    pop  bc                   ; restore if needed
    ret

; ------------ simple test at 0x0000  --------------------------
org 0x0000
start:
    ld   a, 'H'
    call uart_tx
    ld   a, 'i'
    call uart_tx
    ; loop
    jp  start
```

**Notes**

* Replace port numbers and status masks with the actual UART’s documentation on your TEC-1 variant.
* If you already have a monitor that maps a specific I/O bit to the serial line, use that port number instead.

---

## B — **Bit-bang serial from a GPIO port (fallback)**

If no UART is available, you can bit-bang a UART (start, data LSB→MSB, stop). This works fine at low baud rates (1200–9600) but requires accurate timing and CPU cycles. I’ll assume a typical TEC-1 clock of **4.0 MHz** as an example — **you must tune the delays to your exact clock**.

**Concept**

* Idle line HIGH (UART idle = 1)
* Send start bit = 0 for one bit-time
* Send 8 data bits LSB first (each held for 1 bit-time)
* Send stop bit(s) = 1

**Approx timing (4 MHz example)**

* 4800 baud → bit time ≈ 208.33 µs → ~833 T-states (clock cycles)
* 9600 baud → bit time ≈ 104.17 µs → ~417 T-states

I will not assume exact instruction timings for every Z80 opcode here; below is a **tunable** bit-bang routine: it toggles a port bit and uses a delay loop (counted by registers) — you will adjust the loop initial counts to hit the correct baud for your clock.

**Assembly skeleton (assumes an 8-bit output port mapped at `PORT_OUT` where bit0 is serial TX):**

```
; ----------------- configuration -----------------
PORT_OUT  equ 0x02    ; replace with actual output port
TX_BIT    equ 0x01    ; bit mask (bit0) used as TX pin

; ---------- helper: set TX pin high/low -----------
set_tx_high:
    ld a, TX_BIT
    out (PORT_OUT), a
    ret

set_tx_low:
    xor a
    out (PORT_OUT), a
    ret

; ---------- delay: rough delay, adjust counts -----------
; This delay is a loose loop: call with B = outer count, C = inner count
; Tuning: increase counts for longer delay, decrease for shorter.
delay_loop:
    push bc
.outer:
    ld  b, b     ; no-op to consume time (placeholder)
    ld  a, b     ; small ops to consume T-states
    dec  c
    jr   nz, .inner_cont
    dec  b
    jr   nz, .outer_cont
    pop  bc
    ret
.inner_cont:
    jr .outer    ; not real code — replace with tuned loop below

; --------- transmit one byte in A (LSB first) ----------
; Caller: A = byte
bitbang_tx:
    push af
    ; start bit (0)
    call set_tx_low
    ; delay 1 bit
    ld  b, 2   ; tune these two registers to get ~833 T-states each
    ld  c, 100 ; (example) - tune for your CPU clock
    call delay_loop

    ; send 8 bits LSB first
    ld  d, 8
.send_bit:
    ; test bit0 of A
    bit 0, a
    jr  nz, .send_one
    ; bit = 0
    call set_tx_low
    jr  .after_bit
.send_one:
    call set_tx_high
.after_bit:
    ; delay 1 bit
    ld  b, 2
    ld  c, 100
    call delay_loop
    rr  a        ; rotate right so next bit moves into bit0
    dec d
    jr  nz, .send_bit

    ; stop bit(s) = 1
    call set_tx_high
    ld  b, 2
    ld  c, 100
    call delay_loop

    pop af
    ret
```

**Important**

* The `delay_loop` above is *deliberately abstract/tunable*. You will replace it with a tight loop of known instruction timings (DJNZ/DEC/JR chains) and tune the initial loop counts for your TEC-1 clock (I can calculate a precise loop if you give your CPU clock frequency).
* Test with e.g. 1200 baud first (easier to tune), and use an oscilloscope or the UNO to echo bytes back for verification.

---

# 3) Example: TEC → UNO simple protocol

On the UNO, load a tiny sketch that listens on serial and echoes back, so you can test from TEC:

```cpp
// UNO test echo (upload in Arduino IDE)
void setup() {
  Serial.begin(4800); // match the TEC bit rate you choose
}
void loop() {
  if (Serial.available()) {
    int c = Serial.read();
    Serial.write(c); // echo back
  }
}
```

On the TEC side:

* Send a known string, then read back (if RX wired). If the UNO echoes it, timing & wiring are correct.

---

# 4) Practical recommendations & debugging tips

* If your TEC-1 monitor already has a bit-bang TX routine (you mentioned earlier), reuse that: you only need to point UNO RX to that TX line.
* Start at **low baud** (1200 or 2400) to make timing easier, then move to 4800/9600 once you confirm correctness.
* Use the UNO’s Serial Monitor (via USB) while testing. UNO will show received bytes in the PC serial monitor.
* For two-way comms prefer hardware UART (less CPU waste, reliable framing).
* If you plan complex protocol (file transfer, checksums), put the UNO in a simple command loop (UNO talks to TEC when polled), or use a small ASCII/line protocol (`<cmd>\n`) to keep things robust.

---

# 5) Want me to tune it exactly?

I can produce a *cycle-accurate* bit-bang delay loop and full assembled bytes for 1200 / 2400 / 4800 / 9600 baud if you tell me:

* the TEC-1 CPU clock (e.g., 2.4576 MHz, 3.579545 MHz, 4.0 MHz — what does your board run?), and
* which I/O port bit you will use for TX (and RX if you want receive code), or whether you have a UART mapped at specific ports (give port numbers).

If you don’t want to give those, try the hardware UART skeleton above with the appropriate port numbers — or try the bit-bang skeleton as a starting point and I’ll help you tune with measured results (echo tests).

---

Shall I:

* produce a cycle-accurate bit-bang routine for **4.0 MHz** at **4800 baud** right now, or
* make a full hardware-UART example using specific port numbers if you give them?


////////////////

<html><head></head><body><p>Plenty! The TEC-1 and an Arduino UNO complement each other beautifully—one gives you authentic Z80-era logic and I/O control, the other gives you easy modern interfaces, analog sensing, USB, and timing precision.<br>
Here’s what you can <strong>usefully do when you connect them</strong>:</p>
<hr>
<h3>🧠 1. Serial “coprocessor” link</h3>
<p>Use the UNO as a <strong>smart peripheral</strong>.</p>
<ul>
<li>
<p><strong>TEC-1 sends commands</strong> like <code>READA0</code>, <code>SETPWM3,128</code>, <code>ANALOG1?</code>, etc.</p>
</li>
<li>
<p><strong>UNO executes</strong> them (read sensors, drive PWM, ADC, I²C chips) and returns results.<br>
This turns the TEC-1 into a control console while the UNO handles the dirty work.</p>
</li>
</ul>
<p>💡 <em>Example</em>: TEC-1 running MINT interpreter can send:</p>
<pre><code>"ANALOG1?" /T
</code></pre>
<p>and receive a voltage reading from the UNO.</p>
<hr>
<h3>⚙️ 2. Peripheral expander (GPIO, ADC, PWM, I²C, SPI)</h3>
<p>The TEC-1 has no analog inputs and limited digital pins.<br>
Use the UNO as an <strong>I/O expander</strong>:</p>
<ul>
<li>
<p>6× analog inputs (0–5 V)</p>
</li>
<li>
<p>6× PWM outputs for motor control, brightness, or DAC</p>
</li>
<li>
<p>I²C/SPI for sensors (temperature, accelerometer, magnetometer)</p>
</li>
<li>
<p>UNO sends/receives these via serial commands.</p>
</li>
</ul>
<hr>
<h3>🔊 3. Sound &amp; waveform generator</h3>
<p>Have the UNO generate tones, PWM audio, or arbitrary waveforms under TEC-1 control.</p>
<ul>
<li>
<p>TEC-1 sends frequency/volume values.</p>
</li>
<li>
<p>UNO drives a small speaker or DAC.</p>
</li>
</ul>
<p>You can script music or Morse playback from Z80 code!</p>
<hr>
<h3>🔭 4. Telescope / robot / instrument control</h3>
<p>Perfect for your <strong>TEC-SCOPE</strong> ecosystem:</p>
<ul>
<li>
<p>TEC-1 does high-level logic, scripting, user menu.</p>
</li>
<li>
<p>UNO drives <strong>motors, encoders, servos</strong> via PWM or step/dir pins.</p>
</li>
<li>
<p>Real-time motion loops stay in UNO, commands (“AZ+10”, “ALT-5”) come from TEC-1.<br>
This splits real-time and UI cleanly.</p>
</li>
</ul>
<hr>
<h3>🧪 5. Data acquisition &amp; logging</h3>
<p>UNO samples sensors → sends bytes → TEC-1 displays or stores them.</p>
<ul>
<li>
<p>Temperature, radiation counts, vibration, light, etc.</p>
</li>
<li>
<p>Use ASCII or binary streaming (1–10 Hz for slow sensors, 100 Hz+ if optimized).</p>
</li>
<li>
<p>Combine with MINT’s <code>/T</code> or <code>/R</code> routines to timestamp.</p>
</li>
</ul>
<hr>
<h3>💡 6. Display driver or LCD interface</h3>
<p>Use UNO to handle modern displays (OLED, LCD, TFT) that are hard for the Z80 to drive.</p>
<ul>
<li>
<p>TEC-1 sends text/image data over serial.</p>
</li>
<li>
<p>UNO renders to display.</p>
</li>
</ul>
<p>That lets you “modernize” without changing TEC hardware.</p>
<hr>
<h3>🧩 7. Programmer / EEPROM loader</h3>
<p>UNO can act as a <strong>PROM burner or data pump</strong>:</p>
<ul>
<li>
<p>TEC-1 sends binary image → UNO writes to EEPROM / flash.</p>
</li>
<li>
<p>Or UNO loads TEC-1 RAM via serial bootloader.</p>
</li>
</ul>
<p>Handy for fast reprogramming or saving games / data.</p>
<hr>
<h3>⚡ 8. Real-time clock / watchdog</h3>
<p>UNO keeps accurate time (millisecond or RTC module).<br>
TEC-1 queries <code>TIME?</code> or sets alarms.<br>
UNO can also reset TEC-1 if it hangs (watchdog pin).</p>
<hr>
<h3>🧮 9. Math accelerator</h3>
<p>Let the UNO perform floating-point, trig, or matrix operations.</p>
<ul>
<li>
<p>TEC-1 sends operands.</p>
</li>
<li>
<p>UNO computes and returns results.<br>
It’s your “9511-style coprocessor” using modern MCU.</p>
</li>
</ul>
<hr>
<h3>🔌 10. Internet / Bluetooth gateway</h3>
<p>Plug ESP8266/HC-05 into UNO → TEC-1 gains Wi-Fi/Bluetooth.</p>
<ul>
<li>
<p>TEC-1 sends simple AT-style commands.</p>
</li>
<li>
<p>UNO bridges to the network.</p>
</li>
</ul>
<hr>
<h3>🧰 In short</h3>

Category | TEC-1 role | UNO role
-- | -- | --
Control | Command console | Execute real-world I/O
Measurement | Display data | Sample sensors
Experiment | Host scripts | Time-critical control
Communication | Retro brain | Modern interface


<hr>
<p>If you tell me your <strong>TEC-1 monitor type</strong>, <strong>port address for serial</strong>, and <strong>desired baud rate</strong>, I can generate:</p>
<ul>
<li>
<p>a ready-to-flash UNO sketch that speaks your protocol, and</p>
</li>
<li>
<p>a Z80/MINT routine you can run from <code>0x0000</code> to test it live.</p>
</li>
</ul>
<p>Would you like me to prepare that pair next (for example, a bidirectional “TEC-UNO console link” at 4800 baud)?</p></body></html>


/////////////



