hello## 3. Project Flow Screens and Flow

This section describes the basic screens of the JU CSE Sports Portal project and shows how a user can move between them. Each screen serves a specific purpose and provides smooth navigation across the system.

## 3.1 Basic Screens

1. **Homepage / Start Screen**  
   - Entry point of the portal with project title and welcome message.  
   - Leads directly to the **Main Menu**.  

2. **Main Menu**  
   - Central navigation hub.  
   - Options:  
     - **Start Game** → navigates to **Login / Player Setup**.  
     - **Options / Settings** → sound, graphics, and controls.  
     - **Breaking News** → latest announcements and event highlights.  
     - **Exit** → terminates the system and shows **Closing Credits**.  

3. **Login / Player Setup**  
   - Players can log in or register.  
   - Allows profile creation (username, avatar, etc.).  
   - Successful login leads to **Gameplay**.  

4. **Gameplay**  
   - Core interactive part of the project.  
   - Includes adventure mode, challenges, and levels.  
   - Player progress can be stored and later viewed in **Hall of Fame / High Scores**.  

5. **Breaking News**  
   - Displays system announcements and updates.  
   - Accessible from the **Main Menu**.  

6. **Hall of Fame / High Scores**  
   - Displays top scores, achievements, and rankings.  
   - Accessible after gameplay or from the **Main Menu**.  

7. **Exit / Closing Credits**  
   - Shows acknowledgments and project credits.  
   - Final screen before the system closes.  

---

## 3.2 Screen Flow Diagram below

```mermaid
flowchart TD
    A[Homepage / Start Screen] --> B[Main Menu]

    B -->|Start Game| C[Login / Player Setup]
    C --> D[Gameplay]
    D --> E[Hall of Fame / High Scores]
    E --> B

    B -->|Options| F[Settings Screen]
    B -->|Breaking News| G[Breaking News Screen]
    B -->|Exit| H[Closing Credits]

    D --> B
