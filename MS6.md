# 1. Value Proposition

## 1.1 Problem Overview

Food waste at household level in Bogotá represents a significant economic and environmental challenge. According to the National Planning Department (DNP), 34% of the food produced in Colombia is lost, equivalent to nearly 10 million tons per year. Additionally, food loss and waste generate approximately 8% of the country's greenhouse gas emissions, contributing directly to climate change and resource inefficiency.

At household level, food waste is mainly caused by poor meal planning, overbuying, forgotten items stored in refrigerators or pantries, and inadequate storage practices. These behaviors not only increase environmental impact but also result in unnecessary financial losses for families.

Reducing household food waste therefore has a dual impact:
- Improving environmental sustainability by lowering emissions and resource waste.
- Helping families save money through better food management.

---

## 1.2 Target Users

**Primary Users:**
- Families in urban areas (especially medium to large households)
- Budget-conscious households
- Individuals interested in sustainability

**Secondary Users:**
- Young professionals managing their own groceries
- Students living independently
- Environmentally conscious consumers

**Key User Characteristics:**
- Regular grocery shoppers
- Limited time for meal planning
- Interest in saving money
- Moderate familiarity with mobile applications

---

## 1.3 Existing Solutions

Current alternatives include:
- Basic reminder apps
- Generic recipe platforms
- Manual budgeting tools
- Simple grocery list applications

### Limitations of Existing Solutions:
- They do not integrate real-time food inventory tracking.
- They fail to connect expiration monitoring with actionable solutions.
- They rarely translate food waste into financial impact.
- They lack personalization based on user habits or climate conditions.

### Identified Gap:
There is not a single integrated platform that combines inventory management, predictive alerts, financial awareness, and personalized behavioral insights into one accessible ecosystem focused specifically on reducing household food waste.

---

## 1.4 Our Value Proposition

Our application delivers a smart, accessible, and proactive solution that helps households reduce food waste while saving money and improving daily organization.

Unlike conventional reminder apps or recipe platforms, this solution integrates:

- Real-time grocery inventory tracking  
- Automatic expiration monitoring  
- Smart recipe recommendations based on soon-to-expire ingredients  
- Financial impact visualization  
- Personalized storage guidance adapted to climate conditions  

The core value of the application lies in making food waste visible, measurable, and controllable. By translating discarded food into clear economic loss indicators and savings metrics, users gain immediate awareness of how everyday decisions impact their household budget.

Instead of simply notifying users about expiring products, the app provides actionable solutions that encourage proactive consumption. This shifts the focus from reactive disposal to preventive management.

Additionally, the platform adapts to each user’s behavior patterns and environment, increasing long-term engagement and supporting sustainable habit formation without requiring drastic lifestyle changes.

---

## Value Proposition Statement

The application transforms household food management into a proactive, data-driven system that reduces waste, saves money, and promotes sustainable consumption. By combining smart tracking, predictive alerts, financial transparency, and personalized recommendations, the app empowers families to maximize the value of every product they purchase.

---

## Core Benefits

### 1. Economic Value
Reduces unnecessary grocery spending by minimizing food spoilage and improving consumption planning.

### 2. Practical Value
Simplifies household organization through automated tracking, smart reminders, and recipe suggestions.

### 3. Sustainable Value
Encourages responsible consumption habits that contribute to environmental impact reduction.

---

# 2. UI/UX Design Definition

## 2.1 Colour Palette
![Color Palette](https://github.com/user-attachments/assets/224d2447-d59f-4087-9ee1-73f8f1d1dd40)

### Rationale
- Emotional intention is trust, calmness and enviromental: The palette is anchored by a Primary Green range, which is universally associated with sustainability, freshness, and environmental care. The inclusion of soft Secondary earthy tones (oranges and browns) creates a grounded, kitchen-friendly atmosphere that evokes a sense of home and warmth.
- Accessibility considerations (contrast ratios, readability):
   - The palette follows a numerical scale (50–900), allowing for clear differentiation between background colors (low numbers) and text or interactive elements (high numbers).
   - High-contrast tones (800–900) in the Gray and Primary scales ensure that typography remains readable for all users, meeting standard WCAG contrast requirements.
   - The Success (Green), Warning (Orange/Yellow), and Error (Red) scales provide clear, color-coded feedback that is intuitive, helping users quickly identify the status of their food (e.g., "Expiring Soon" vs. "Expired").

- Brand alignment: The overall "natural" color harmony reinforces the app’s identity as a bridge between technology and responsible, conscious consumption and the selection of greens directly reflects the mission to reduce food waste and support environmental sustainability.

---

## 2.2 Typography (Fonts)

### Primary Font
- **Font name:** Roboto
- **Usage:** (headings, titles, buttons) Body text, captions, descriptions, and supporting information
- **Reason for selection:** Roboto was chosen for body text due to its high legibility and optimization for digital screens. Designed specifically for user interfaces, it performs well at smaller sizes and in dense content areas. Its neutral and balanced character ensures readability while allowing the primary font (Montserrat) to maintain visual hierarchy and emphasis.

### Secondary Font
- **Font name:** Montserrat
- **Usage:** (body text, captions) Headings, section titles, buttons, and key interface elements
- **Reason for selection:** Montserrat was selected as the primary font because of its geometric structure and strong visual presence, which makes it highly effective for establishing hierarchy in the interface. Its modern and clean aesthetic aligns well with contemporary mobile app design, helping the app feel structured, professional, and visually consistent. The slightly wider letterforms enhance clarity in titles and call-to-action elements without overwhelming the layout.

### Accessibility Considerations
- Font size hierarchy: A clear typographic scale is implemented to reinforce hierarchy and readability. Headings use larger weights and sizes (e.g., 24–32px), subheadings are moderately scaled (18–22px), and body text remains within an accessible range (14–16px) to ensure clarity across devices.
- Line spacing: Body text maintains a line-height of approximately 1.4–1.6 to improve scanning and reduce visual fatigue, especially on mobile screens.
- Readability for target users: Both Montserrat and Roboto are sans-serif fonts optimized for screen display, ensuring high contrast, clean letterforms, and good legibility for users across different age groups and device resolutions. The combination supports accessibility best practices by avoiding overly decorative typography and maintaining consistent visual rhythm.

---

## 2.3 Icons and Images

### Icon Style
- Style type: Minimalist and rounded
- Source: Google Fonts

### Image Style
- Photography and Illustrations
- Tone friendly and professional. Using minimalism.
- Purpose: Descriptive imagery that supplements text, making the content easier to digest.

### Rationale
- Support usability: Consistent iconography and clear imagery act as "visual signposts." By using a minimal style, we ensure that the interface remains uncluttered, allowing users to navigate the application intuitively without needing extensive written instructions.
- Improve recognition: The human brain processes images significantly faster than text. By using minimalism on photography/illustrations, the system relies on recognition rather than recall. Users can identify features at a glance based on previous digital experiences.
- Reduce cognitive load: A minimalist and rounded design language reduces "visual noise." By simplifying complex data into clean illustrations and organized layouts, we prevent the user from feeling overwhelmed. This allows them to focus their mental energy on completing tasks efficiently rather than deciphering the interface

---

## 2.4 UI Prototype

### Low-Fidelity Prototype
- Description: A low-fidelity UI prototype presented as a draft wireframe board. Screens are simplified using basic shapes, placeholders, short labels, and generic icons. It does not focus on visual polish; its goal is to communicate layout, hierarchy, and user flow.

- Purpose: Quickly validate whether the app supports the value proposition of reducing household food waste, saving money, and improving daily organization. It is used to test the main user flows, confirm the information architecture and content placement across screens, and check visual hierarchy to ensure users notice the most important elements first. It also ensures consistency with the UI/UX definition, including green tones for trust and sustainability, clear Success/Warning/Error feedback, readable Montserrat/Roboto typography, and minimalist rounded icons. Finally, it helps identify usability issues early, such as unnecessary steps, unclear labels, or cognitive overload, before moving to a high-fidelity prototype.

- Key screens included: https://miro.com/welcomeonboard/b1dJZVBCd25PUEVnZTdsU3VDMzAyWS9hY2VhYXRBRDFKY3hCZ0loby82QldsTWFIbnozT2RrT3RDWm55T3dSUlB1RlFjanAwUis3RnZnREFpQVZVcms1TDNCR25kWVlrMjNjQmtKZEFQazc2T3BKYk9tdTYxUDNBN0FmV2RGSHJyVmtkMG5hNDA3dVlncnBvRVB2ZXBnPT0hdjE=?share_link_id=64714190335


### High-Fidelity Prototype
- Tool used: Figma
- Main screens:
  - Home
  - Pantry
  - Chef
  - Profile
- Link (if applicable): [Prototype Second Serving](https://www.figma.com/design/4rLP7PUBVIgC5Egeb2fJC3/Second-Serving---UI-Design?node-id=0-1&t=X57paTgrMaShHFEF-1)

### Design Decisions
- Layout structure: The application utilizes a card-based grid system to organize the digital inventory and proactive tools efficiently. By employing a responsive layout with strategic white space, the interface remains uncluttered across various mobile devices. This structured approach ensures that complex data, such as waste patterns and financial reports, is presented in a modular and scannable format, allowing users to navigate between inventory management and sustainable recipe suggestions without visual fatigue.
- Information hierarchy: A clear visual scale prioritizes items nearing expiration, using bold typography and high-contrast colors from the brand palette to direct immediate attention. Primary actions, such as adding groceries or viewing savings, are emphasized through distinct visual weight, while secondary metadata remains subtle. This hierarchy relies on recognition rather than recall, ensuring that users can instantly identify urgent tasks and key financial insights within their household food management flow.
- Interaction feedback: The system provides immediate confirmation for every user action, such as logging food or marking items as wasted, to ensure reliability and trust. Visual cues, including smooth transitions and color-coded status updates (Success, Warning, and Error), offer real-time guidance on food freshness and system state. This continuous feedback loop reinforces positive behavioral changes and reduces cognitive load by clearly communicating the impact of the user’s interactions with the platform.

---

## 2.5 Navigational Patterns

### Navigation Type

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