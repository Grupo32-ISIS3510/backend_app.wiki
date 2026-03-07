# MS7 – Week 7

## 1. Value Proposition – Smart & CAS Features

At this point, our solution's basic value proposition has been identified: a mobile application that combats household food waste in Bogotá by integrating a digital inventory system with proactive consumption tools. Now, we complement this proposition by describing how **Smart features** and **CAS (Context-Aware Systems) features** help generate additional value.

### 1.1 How do Smart Features help generate value?

Smart features leverage artificial intelligence and data analytics to transform raw user data into actionable insights, moving the app beyond a simple inventory tracker into an intelligent food management assistant.

| Smart Feature | Description | Value Generated |
|---|---|---|
| **AI-based Food Recognition** | The app uses the device camera to automatically identify food items and read expiration dates when the user scans a product. | Reduces manual data entry effort by up to 80%, lowering the barrier to consistent inventory tracking and increasing adoption. |
| **Recipe Recommendations from Expiring Items** | A recommendation engine analyzes the user's inventory and suggests creative recipes using ingredients that are nearing their expiration date. | Turns potential waste into meals, directly reducing food loss while helping users discover new recipes they would not have considered otherwise. |
| **Waste Pattern Analysis** | The app tracks and analyzes the user's historical waste data to identify recurring patterns (e.g., "you consistently waste lettuce bought on Mondays"). | Enables users to make data-driven changes to their shopping habits, breaking the cycle of repetitive waste and generating measurable economic savings. |
| **Personalized Storage Tips** | Based on the specific food item and the user's storage behavior history, the app provides tailored preservation advice. | Extends the effective shelf life of groceries by guiding users on optimal storage methods, reducing spoilage caused by incorrect handling. |

### 1.2 How do CAS (Context-Aware Systems) Features help generate value?

CAS features use contextual information from the user's environment—such as geographic location, time, and household composition—to adapt the app's behavior in real time, making recommendations more relevant and timely.

| CAS Feature | Description | Value Generated |
|---|---|---|
| **Geography-based Preservation Recommendations** | The app detects the user's city and adapts storage tips and estimated shelf life based on local climate conditions. For example, in Bogotá (2,600 m altitude, cold and dry), tomatoes can last 3–4 days outside the fridge; in Cartagena (sea level, hot and humid), they require immediate refrigeration. | Provides accurate, location-specific guidance instead of generic tips, directly preventing spoilage caused by climate-unaware storage decisions. |
| **Optimal-Time Notifications** | The app learns the user's daily routines and consumption patterns to deliver expiration alerts at the most effective moment (e.g., before the user typically starts cooking, not at 3 AM). | Increases notification engagement and action rates by delivering alerts when the user is most likely to act on them, rather than being dismissed or ignored. |
| **Location-based Shopping Reminders** | When the user is near a supermarket (detected via GPS), the app can suggest restocking items that are running low in their inventory. | Reduces forgotten purchases and unnecessary trips by leveraging the user's real-time location, improving shopping efficiency. |
| **Household Context Adaptation** | The app considers the number of household members and their consumption patterns to adjust suggested portions, shopping quantities, and alert frequency. | Prevents overbuying by aligning recommendations with the household's actual consumption capacity, which is the root cause of waste identified in user interviews. |

---

## 2. UI/UX Mockups

At this point, all important UI/UX aspects have been defined (colour palette, fonts, icons, images, illustrations, navigational patterns). Below, we apply these aspects to **12 views** (2 per team member) of the application prototype.

### 2.1 UI/UX Design System

#### Colour Palette
<img width="783" height="292" alt="imagen" src="https://github.com/user-attachments/assets/36dd3458-729d-4c82-8773-60a29742e908" />
The color palette of Second Serving was selected to visually communicate sustainability, freshness, and food awareness while maintaining a warm and approachable user experience. The different shades of green (#386641, #6a994e, #a7c957) represent nature, freshness, and environmental responsibility, reinforcing the app’s goal of reducing food waste and promoting sustainable consumption habits. The neutral beige tone (#f2e8cf) provides visual balance and creates a clean, soft background that improves readability and usability across the interface. Finally, the orange accent (#eb5e28) introduces warmth and energy, symbolizing food, action, and urgency—particularly useful for highlighting important elements such as expiring items or alerts. Together, this palette creates a visual identity that connects sustainability with everyday food management while maintaining a friendly and modern aesthetic.

#### Fonts
<!-- TODO: Add font choices -->
<img width="417" height="628" alt="imagen" src="https://github.com/user-attachments/assets/1cda939c-2bf1-4230-943b-09932a1f43da" />

### Primary Font
- **Font name:** Roboto
- **Usage:** (headings, titles, buttons) Body text, captions, descriptions, and supporting information
- **Reason for selection:** Roboto was chosen for body text due to its high legibility and optimization for digital screens. Designed specifically for user interfaces, it performs well at smaller sizes and in dense content areas. Its neutral and balanced character ensures readability while allowing the primary font (Montserrat) to maintain visual hierarchy and emphasis.

### Secondary Font
- **Font name:** Montserrat
- **Usage:** (body text, captions) Headings, section titles, buttons, and key interface elements
- **Reason for selection:** Montserrat was selected as the primary font because of its geometric structure and strong visual presence, which makes it highly effective for establishing hierarchy in the interface. Its modern and clean aesthetic aligns well with contemporary mobile app design, helping the app feel structured, professional, and visually consistent. The slightly wider letterforms enhance clarity in titles and call-to-action elements without overwhelming the layout.

The typography of Second Serving combines Roboto and Montserrat to create a modern, clear, and user-friendly visual identity. Roboto is used as the primary font for body text and interface elements because of its high readability on digital screens and its balanced geometric structure, which makes it ideal for mobile applications where clarity and usability are essential. Montserrat, on the other hand, is used for headings and titles due to its bold and distinctive style, helping key information stand out while giving the app a modern and approachable personality. Together, these fonts create a clear visual hierarchy that improves readability and enhances the overall user experience, ensuring that users can quickly understand information such as notifications, food inventory, and expiration alerts.


#### Icons
<!-- TODO: Add icon set description -->
<img width="781" height="248" alt="imagen" src="https://github.com/user-attachments/assets/ceb3c788-541c-4973-8b99-3a1ad793e3d7" />

The footer icons of Second Serving were selected to provide clear and intuitive navigation across the main sections of the application. Each icon represents a core functionality of the app—such as the home dashboard, food inventory, recipes or meal suggestions, and the users profile allowing users to quickly access the most important features with minimal cognitive effort. The icons follow a simple and modern visual style that aligns with the overall design language of the app and ensures consistency with the color palette and typography. By using recognizable symbols and maintaining visual simplicity, the footer navigation supports usability and accessibility, helping users easily understand where they are in the application and move efficiently between key tasks related to food management and waste reduction.

#### Images & Illustrations
<!-- TODO: Add illustration style description -->
<img width="411" height="611" alt="imagen" src="https://github.com/user-attachments/assets/dd05027f-644c-4bd5-91d7-72cdd2f72ba3" />
<img width="278" height="444" alt="imagen" src="https://github.com/user-attachments/assets/cef72a4f-1b16-4f6a-9848-5d04c9f0c5ce" />
<img width="288" height="370" alt="imagen" src="https://github.com/user-attachments/assets/eaa6670c-2dd0-42a7-b45b-2b84efe316f0" />

The illustrations and images used in Second Serving were chosen to create a friendly, intuitive, and food-centered visual experience. The onboarding illustrations use a simple flat style with warm colors and recognizable grocery items to clearly communicate core actions such as scanning products and managing food inventory. These visuals help new users quickly understand how the app works without relying heavily on text. For the product and recipe sections, realistic food photography is used to make ingredients and meals visually appealing and easy to recognize. This combination of playful illustrations and clean food images helps maintain a balance between approachability and clarity, reinforcing the app’s focus on everyday food management while making the interface engaging and easy to navigate.


#### Navigational Patterns
<!-- TODO: Add navigation pattern description (e.g., bottom tab bar, stack navigation) -->
The application employs a **hybrid navigation model** combining bottom navigation, tab navigation, and modal screens to ensure intuitive and efficient user interaction.

- **Bottom Navigation Bar:**  
  Located at the bottom of the screen for easy thumb access, it provides persistent access to the four core sections of the app:
  - **Home:** Dashboard with summary of expiring items, money saved, CO2 avoided, and quick actions.
  - **Pantry:** Digital inventory of all food items, with options to add, view, and manage products.
  - **Chef:** Recipe suggestions based on current inventory, especially items close to expiration.
  - **Profile:** User settings, preferences, and account management.

- **Tab Navigation:**  
  Within the Pantry section, tabs allow users to filter items efficiently:
  - **All items:** Complete list of inventoried products.
  - **Expiring soon:** Items that need immediate attention.
  - **Consumed:** History of consumed items (optional, depending on design).

- **Modal Screens:**  
  For focused tasks, modal overlays are used to avoid losing context:
  - **Scanning screen:** Camera-based food recognition.
  - **Add item manually:** Form for manual entry.
  - **Recipe details:** Full recipe view with instructions.

**Reason for selection:**  
Bottom navigation ensures that core features are always one tap away, reducing cognitive load. Tabs within Pantry allow quick filtering without navigating away. Modal screens keep the user focused on the current task while preserving the underlying navigation state.

---

### User Flow

To illustrate the navigation logic, here is the primary flow for adding a new item to the inventory:

- **Entry point:**  
  The user launches the app and lands on the **Home** screen, where they see an overview of expiring items and savings. From there, they can tap the **Pantry** icon in the bottom navigation bar.

- **Main task flow:**  
  1. **Pantry screen:** The user views their current inventory. To add a new item, they tap the floating action button (**+**).  
  2. **Add options:** A modal appears with two choices: **Scan with camera** or **Enter manually**.  
  3. **Scanning:** If the user selects scan, the camera opens. The app detects food items (e.g., milk, tomatoes) and displays a preview list.  
  4. **Confirmation:** The user selects the correct items and confirms the details (expiration date, quantity).  
  5. **Inventory update:** The items are added to the inventory, and the user returns to the Pantry screen with the updated list.

- **Exit or confirmation flow:**  
  After successful addition, a brief success message (toast) appears: *"Items added to pantry"*. The user remains in the Pantry screen, ready to continue managing their inventory.

---

### Usability Considerations

The navigation design incorporates key usability principles to enhance the user experience:

- **Minimized steps:**  
  - Scanning reduces manual entry to a single confirmation step.  
  - Floating action buttons provide direct access to primary actions.  
  - Bottom navigation eliminates the need for back buttons to switch sections.

- **Clear feedback:**  
  - Every user action (add, delete, consume) triggers immediate visual feedback (toast messages, color changes).  
  - Items approaching expiration are color-coded (green: fresh, yellow: soon, red: expiring today).  
  - Loading indicators appear during scanning or data synchronization.

- **Error prevention:**  
  - Before deleting an item, a confirmation dialog prevents accidental loss.  
  - Expiration dates are validated to avoid past dates.  
  - If scanning fails, the app offers manual entry as a fallback.

- **Consistency across screens:**  
  - All primary action buttons use the same green color (#379634).  
  - Delete actions consistently use red (#F04438).  
  - Bottom navigation icons remain in the same order throughout the app.  
  - Typography hierarchy (headings, body, captions) is uniform across all sections.

These patterns ensure that users can navigate the app effortlessly, focus on their goals, and build confidence in using the tool daily.

---

### 2.2 Mockup Views

<img width="412" height="917" alt="Splash screen(1)" src="https://github.com/user-attachments/assets/9cd4b4be-66b5-4826-9444-227206507839" />


#### Views 1–2: Onboarding & Login (Felipe)
<!-- TODO: Add mockup images -->
<img width="412" height="917" alt="Onboarding screen" src="https://github.com/user-attachments/assets/50ebe620-6ef9-484a-81c1-5ed87a18f5de" />
<img width="412" height="917" alt="Create Account-1" src="https://github.com/user-attachments/assets/505e67a3-c524-4a7a-8bd3-1e15276306fd" />
<img width="412" height="917" alt="Create Account-2" src="https://github.com/user-attachments/assets/e88c25ac-95e1-4ee6-aec0-2602b6663a02" />
<img width="412" height="917" alt="Create Account-2(1)" src="https://github.com/user-attachments/assets/634a6f8b-631f-4a67-b1e5-7cd624cb7fb5" />
<img width="412" height="917" alt="Onboarding screen-1" src="https://github.com/user-attachments/assets/a9cca3a9-3152-44a8-8833-160b6fb89e27" />
<img width="412" height="917" alt="Onboarding screen-2" src="https://github.com/user-attachments/assets/c5a18fc9-fdec-49d2-ab96-9964630fb8b0" />
<img width="412" height="917" alt="Onboarding screen-3" src="https://github.com/user-attachments/assets/05c24dad-3741-4e29-8de6-f71ba423b960" />






---

#### Views 3–4: Home Dashboard & Notifications (Jesed)
<img width="706" height="1600" alt="image" src="https://github.com/user-attachments/assets/4bc4d89f-44f4-4bd8-ae87-61eaff6b326e" />
<img width="706" height="1600" alt="image" src="https://github.com/user-attachments/assets/9cdba36f-7944-4daf-98e6-1e8051bb3b80" />

---

#### Views 5–6: Add Food Item & Inventory List (Gabriela)
<img width="590" height="1600" alt="image" src="https://github.com/user-attachments/assets/ee5a5140-55af-4200-9a66-48328e8b8fd7" />
<img width="706" height="1600" alt="image" src="https://github.com/user-attachments/assets/6d6cd40d-16ae-4f2c-a912-d1ad54186946" />

---

#### Views 7–8: Food Detail & Preservation Tips (Juan)
<img width="592" height="1600" alt="image" src="https://github.com/user-attachments/assets/70ee2de8-7a91-42f5-9fc2-06bb4b719b27" />
<img width="498" height="1600" alt="image" src="https://github.com/user-attachments/assets/382c00b1-4071-4048-8f16-cd02089b560c" />


---

#### Views 9–10: Recipe Suggestions & Recipe Detail (Jerónimo)
<img width="417" height="1600" alt="image" src="https://github.com/user-attachments/assets/98d924fe-a18a-4a7b-803a-a36c655a6be7" />
<img width="555" height="1600" alt="image" src="https://github.com/user-attachments/assets/99f82594-6934-4dcc-93b2-121c7b3a3d14" />


---

#### Views 11–12: Waste Reports & Profile/Settings (Miguel)
<img width="706" height="1600" alt="image" src="https://github.com/user-attachments/assets/1a623c89-43f6-41f9-903f-59e2f708c980" />
<img width="584" height="1600" alt="image" src="https://github.com/user-attachments/assets/38bb10c3-cfb3-458a-9a44-38fe22a3f6d3" />

---
