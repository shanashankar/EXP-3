## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |SAHANA SHANKAR | **Reg. No.:** |26002875 |
|---|---|---|---|
| **Date:** |11/11/26 | **Batch / Section:** |260DJ121 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

*[ Insert the direct connection circuit diagram here ]*
<img width="1011" height="756" alt="Screenshot 2026-12-02 161514" src="https://github.com/user-attachments/assets/042e6b47-64f3-49fd-a717-13ed6050b5cd" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |0 |0 |ON |
| 2 |0 |1 |OFF |
| 3 |1 |0 |OFF |
| 4 |1 |1 |ON |

## B. CROSS CONNECTION

### Circuit diagram

*[ Insert the cross connection circuit diagram here ]*
<img width="1027" height="770" alt="Screenshot 2026-12-02 161350" src="https://github.com/user-attachments/assets/201293c8-c4b8-471e-9800-b8823bc0c21d" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |0 |0 |OFF |
| 2 |0 |1 |ON |
| 3 |1 |0 |ON |
| 4 |1 |1 |OFF |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

*[ Paste the Proteus direct connection simulation screenshot here ]*
<img width="1025" height="460" alt="Screenshot 2026-12-02 161415" src="https://github.com/user-attachments/assets/b1d7984e-99fb-4ecc-8711-05c35e8e2cb7" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

*[ Paste the Proteus cross connection simulation screenshot here ]*
<img width="1023" height="445" alt="Screenshot 2026-12-02 161429" src="https://github.com/user-attachments/assets/e745f8ce-9ae8-41b7-a896-4d5315fd9364" />

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
