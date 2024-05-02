## Flipper Information

## How Flippers Work

Flippers are one of the fundamental components of a pinball machine, playing a crucial role in gameplay control and strategy. Essentially, flippers are mechanical devices designed to launch or propel the pinball across the playfield by striking it with a rapidly moving paddle or arm. Here's how they work:

1. **Mechanical Construction:** Flippers typically consist of a few main parts: a bat-shaped paddle or arm, a pivot point or hinge, and a coil-driven mechanism known as a solenoid. The flipper's paddle is attached to a pivot point, allowing it to swing up and down like a see-saw. When activated, the solenoid rapidly pulls the flipper's paddle towards it, causing the flipper to rotate upwards and strike the pinball.

2. **Electrical Control:** The activation of flippers is controlled electronically, usually through a microcontroller such as an Arduino or dedicated pinball machine controller. When a player presses the flipper button, a signal is sent to the microcontroller, which in turn triggers the activation of the solenoid. The solenoid quickly pulls the flipper's paddle, creating the necessary force to propel the pinball.

3. **Timing and Precision:** Timing is crucial in flipper operation. Players must precisely time their flipper button presses to strike the pinball at the right moment, aiming to achieve specific objectives such as hitting targets, activating bonuses, or preventing the pinball from draining through the outlanes. Skilled players develop strategies for maximizing the effectiveness of flipper shots and controlling the ball's trajectory on the playfield.

4. **Gameplay Dynamics:** Flippers significantly influence the flow and pace of pinball gameplay. They introduce an element of skill and dexterity, requiring players to quickly react to the ball's movement and make split-second decisions. Well-designed flipper layouts provide players with a variety of shot opportunities, encouraging strategic play and rewarding precise flipper control.

In summary, flippers are essential components of pinball machines that enable players to interact with the game's mechanics and influence the trajectory of the pinball. Through a combination of mechanical design, electrical control, and player skill, flippers contribute to the dynamic and engaging gameplay experience that defines pinball.


### Design Components:

- **Arduino Uno R3 Microcontroller:** Controls solenoid activation.
  ![Arduino Uno R3](https://github.com/marguerites20/PinballFlippers/assets/93600413/1215d82b-bd52-40de-bd79-804f74fced10)

- **Solenoid:** Propels the flipper to hit the pinball.

  ![Solenoid](https://github.com/marguerites20/PinballFlippers/assets/93600413/019d67f1-9092-4eba-95e9-ec704205ad3c)

- **Flipper Mechanism:** Includes flipper arm and attachment for solenoid.
- **Electrical Components:** Resistors, pushbuttons, diodes, and transistors for control.

### Execution:

1. **Hardware Construction:**
   - Integrated a pushbutton into the flipper mechanism without online guidance.
   - **Innovative Approach:** Brainstormed ideas and custom-designed a mounting mechanism.
   - **Custom Fabrication:** Utilized 3D modeling for compatibility with the flipper assembly.

2. **Electrical Wiring:**
   - Upgraded to a 12V power supply AC adapter for sufficient solenoid power.
   - **Problem Identification:** 5V from Arduino was insufficient for solenoid force.
   - **Solution Implementation:** Integrated 12V power supply with proper voltage regulation.
   ![12V Power Supply](https://github.com/marguerites20/PinballFlippers/assets/93600413/4536b234-5575-4fc2-8bc1-8bb2b26fc575)

3. **Software Integration:**
   - Updated Arduino code for pushbutton and solenoid coordination.
   - **Optimization and Testing:** Ensured compatibility with hardware changes.

4. **Testing and Validation:**
   - Comprehensive testing for functionality and reliability.
   - **Success and Satisfaction:** 12V power supply enhanced performance, resolving initial limitations.

### Flipper Images

- **Cardboard Flippers:**
  ![Cardboard Flippers](https://github.com/marguerites20/PinballFlippers/assets/93600413/b40f934e-f3a4-49ce-b355-7b885a23351c)

- **Flipper Setup:**
  ![Flipper Setup](https://github.com/marguerites20/PinballFlippers/assets/93600413/7532541b-634c-48eb-9fb6-0b6fb0192745)

- **Solenoid Casing:**
<img width="717" alt="Screenshot 2024-05-01 at 11 22 04 PM" src="https://github.com/marguerites20/PinballFlippers/assets/93600413/c8c1e1c3-a089-4e7c-81a5-6e2ab9d73efa">

- **3D Model:**
<img width="246" alt="Screenshot 2024-05-02 at 10 21 32 AM" src="https://github.com/marguerites20/PinballFlippers/assets/93600413/7251a1c3-7096-49f0-a66a-d31fbfc8e785">

### Flipper Demos

Watch the solenoid in action [here](https://youtube.com/shorts/xeH0o7qEMbc?feature=share).
