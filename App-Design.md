
***
***
## Client Request of Design

- Core Purpose
  - Create an updated dining guide
  - Serve as a curated version of a "local restaurants in the Shoals" Google Maps search

- Content Requirements
  - Restaurant Listings
    - Include local restaurants in the Shoals area
    - Provide basic information (name, location, description, links if applicable)

  - Highlighted Restaurants (Live Music)
    - Swampers (priority highlight; part of Renaissance Shoals Hotel)
    - FloBama
    - Lava Room
    - Rising Crust
    - Champy’s
    - Rattlesnake Saloon
    - Include or link to weekly live music schedule page

- Media & Visual Design
  - Branding
    - Use the new logo prominently

  - Images
    - Use provided image gallery for general photography
    - Use food images from restaurant social media pages
    - Optionally pull images from Google listings
    - Maintain consistent visual style

- Structure & Layout
  - Use old dining guide as reference for structure and content
  - Suggested Sections
    - Header / Hero (with logo)
    - Restaurant Listings
    - Featured Live Music Section
    - Image integration throughout
    - Live music schedule link/section

- Functional Requirements
  - Directory-style browsing experience
  - Easy navigation of restaurants
  - Optional:
    - Click-through links to restaurant pages
    - Integration with Google data (images/info)

- Priority Emphasis
  - Highlight Swampers prominently
  - Emphasize live music venues as a key feature

- Flexibility
  - Layout and UI design are open-ended
  - Data sourcing is flexible (Google or social media)
  - Level of interactivity not strictly defined


***
***

## Dev Notes

- Initial Design Choices
  - We wanted to go for a basic webpage design, keeping close to the initial VisitFlorence website design. This would include the header/footer layout, landscape image, basic text, etc. 
  - Based on the Client's request, we are implementing a Map API that will link to the local restaurants. This will show a menu of images and redirect to our second page. The hamburger menu at the top of the page will also redirect to the second page.
  -  Restaurant info and images will be displayed on the second page. It will be a continuous list of the restaurants, adding below each box with the next.


***
### First page

![General App Design](https://github.com/user-attachments/assets/42c22c03-adf1-448d-bce8-8092ffba4b9c)

***
### Second Page
![General App Design Page 2](https://github.com/user-attachments/assets/c22806a0-c74e-43ef-a0a0-a579489e9dab)
***


## Homepage

**Layout:**
- Header with navigation (Home | Restaurants | Contact | Login)
- Full-width interactive map as hero section
- Yellow hint box below map: "Tip: Click on any pinpoint to view restaurant details"
- Featured restaurants section below (card grid)
- Heritage/information sections

**Key Design:**
- Map is the primary focus and entry point
- Restaurant pins are clickable markers
- Featured restaurants in 3-column grid (responsive)
- Cards show image, name, cuisine, rating, and "View Details" button

---

## Map API (Leaflet + OpenStreetMap)

**Layout:**
- Full-width interactive map container
- Restaurant pinpoints with hover effects
- Popup menu on click:
  - Restaurant name & cuisine
  - Address & phone
  - "View Details" button (white text, colored background)
- Geocoding auto-fills coordinates from address fields

**Key Design:**
- Standard map markers (clickable)
- Popup appears on pin click
- "View Details" button leads to restaurant detail page
- Mobile-responsive map container

---

## Contact Page

**Layout:**
- Header navigation
- Contact form container (max-width: 600px, centered)
- Two main sections:

**Section 1: Email Notification Setup**
- Restaurant email input (required)
- Checkbox: "Enable email notification"
- Confirmation email input (if checked)
- Privacy/terms link

**Section 2: Message**
- Name input
- Your email input
- Subject input
- Message textarea

**Footer:** Submit button

**Key Design:**
- Single column, centered layout
- Clear form sections separated visually
- Form validation (required fields marked with *)
- Submit button prominent at bottom

---

## Restaurant Page

**Layout:**
- Header navigation
- Full-width restaurant card section:
  - Large image at top
  - Name, cuisine, rating below image
  - Address, phone, hours
  - Live music info (if available)
  - Description text
  - "View Details" / "Back to List" buttons

**All Restaurants List:**
- 3-column card grid (responsive)
- Each card contains:
  - Restaurant image
  - Name (colored)
  - Cuisine type
  - Rating & review count
  - Address (smaller text)
  - "View Details" button

**Key Design:**
- Image-first approach (visual priority)
- Restaurant details organized vertically
- Grid layout responsive (1 col mobile, 3 col desktop)
- Clear call-to-action buttons

---

## Admin Input Area (Restaurants Page - Logged In Only)

**Layout:**
Located in restaurants.html, visible only to authenticated admins

**Form Structure (Stacked Sections):**

### Section 1: Basic Information (2-column grid)
- Restaurant Name (text input)
- Cuisine Type (dropdown)

### Section 2: Location & Address (Full-width, highlighted)
- Gray background box with left border accent
- Street Address
- City (prefilled: "Florence")
- State (prefilled: "AL")
- ZIP Code
- Green "📍 Auto-fill Coordinates" button below

### Section 3: Operating Details (2-column grid)
- Phone Number
- Opening Time
- Closing Time
- Restaurant Image (file upload)

### Section 4: Description
- Textarea for full description

### Section 5: Ratings & Reviews
- Rating (0-5 number input)
- Number of Reviews

**Submit Button:** "Create Restaurant" (prominent blue button)

**Key Design:**
- Address section stands out (full-width, highlighted)
- Grouped by logical workflow (info → location → timing → media → ratings)
- Separate address fields instead of single input
- Auto-fill button for coordinates
- Color-coded buttons (green for auto-fill, blue for submit)
- Mobile responsive (single column)

---

## Color Scheme (All Pages)

- **Primary:** Purple (#6c5ce7) - Headers, buttons, links
- **Accent:** Blue (#0984e3) - Action buttons, hover states
- **Success/Action:** Green (#4CAF50) - Auto-fill button, positive actions
- **Error/Delete:** Red (#e84393) - Delete buttons, warnings
- **Background:** Light gray (#f9f9f9, #f5f5f5) - Form sections, containers
- **Text:** Dark gray (#333, #555) - Body text
- **Borders:** Light gray (#e1e8ed) - Form field borders

---

## Responsive Design

**Desktop (>1024px):**
- Full-width layouts
- Multi-column grids (2-3 columns)
- Larger font sizes (14-16px)

**Tablet (768px-1024px):**
- 2-column grids
- Medium font sizes (13-15px)
- Adjusted padding

**Mobile (<768px):**
- Single column (stacked)
- Hamburger menu navigation
- Smaller font sizes (12-14px)
- Full-width inputs for easier filling

---

## Key Interaction Patterns

1. **Navigation:** Top header bar, consistent across all pages
2. **Buttons:** Clear visual hierarchy (colors indicate action type)
3. **Forms:** Grouped sections, required fields marked with *
4. **Cards:** Image + text combination, "View Details" as CTA
5. **Focus States:** All inputs show focus with border color change
6. **Hover Effects:** Buttons lift/shadow on hover

---

## Summary

- **Homepage:** Map-first hero with featured restaurants below
- **Map API:** Clickable pins, popups with info and view button
- **Contact:** Simple centered form with two logical sections
- **Restaurant Page:** Large card for detail, grid list below
- **Admin Area:** Stacked form sections, address stands out, organized workflow

