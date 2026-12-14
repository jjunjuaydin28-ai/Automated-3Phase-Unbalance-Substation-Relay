![PROTO 3-Phase Unbalance Substation Relay Schematic](IMG-20261211-WA0004.jpg)
### Sample Calculation

* **Given Currents:** $I_A = 120.0000\text{ A}$, $I_B = 95.0000\text{ A}$, and $I_C = 110.0000\text{ A}$
* **Unknowns:** $I_x$, $I_y$, $|N|$, and $\phi$

#### Formulas
$$|N| = \sqrt{I_x^2 + I_y^2}$$

$$\phi = \arctan\left(\frac{I_y}{I_x}\right)$$

#### Real Axis Component ($I_x$)
$$I_x = 120(0) + 95(-0.5) + 110(-0.5) = 120 - 47.5 - 55 = 17.5000\text{ A}$$

#### Imaginary Axis Component ($I_y$)
$$I_y = 120(0) + 95\left(-\frac{\sqrt{3}}{2}\right) + 110\left(\frac{\sqrt{3}}{2}\right) = 15 \times 0.8660254 = 12.9904\text{ A}$$

#### Vector Magnitude ($|N|$)
$$|N| = \sqrt{(17.5000)^2 + (12.9904)^2} = \sqrt{306.2500 + 168.7505} = \sqrt{475.0005} = 21.7945\text{ A}$$

#### Phase Deviation Angle ($\phi$)
$$\phi = \arctan\left(\frac{12.9904}{17.5000}\right) = \arctan(0.7423) = 36.5868^\circ$$
## 4. 32-Row System Truth Table Matrix

| # | A | B | C | D | E | G1 | G2 | G3 | G4 | Y |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |
| 4 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 5 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 6 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 7 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 0 |
| 8 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 9 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 10 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 11 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 12 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |
| 13 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 14 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 0 | 0 |
| 15 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| 16 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |
| 17 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 18 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| 19 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 20 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 21 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| 22 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| 23 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 24 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 25 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 26 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 27 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |
| 28 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 29 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 30 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 31 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |
| 32 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |
```[span_6](start_span)[span_6](end_span)

### Quick Steps to Paste & Verify

* **Paste inside the `Edit` tab:** Place the cursor where the deleted section was and paste the clean block above so every row stays on its own single line[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).
* **Tap `Preview`:** Confirm the 32 rows render as a proper table with no grey code box or `[span_...]` text[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
* **Tap `Commit changes...`:** Save the updated `README.md` directly to `main`[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span).

http://googleusercontent.com/lmdx_content/wNQwUuViwMlwidIylioBRMjlJXpfvXjQqlglCtEOJDXLClIJcpjMZvDXXUiFEWXirBhipduVxuRedAfIsHCyAvVhCZNrmYRbmoEVgtQsLhIPoxayUGnmWFVxrdHXFAgNWhzWAFxKogsvPIrtgrhtci27405

