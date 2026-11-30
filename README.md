 🍽️ LPU Hostel Mess Menu

A responsive, **HTML and CSS only** webpage for viewing the weekly hostel mess menu at Lovely Professional University (LPU). Pick a day to see its Breakfast, Lunch and Dinner, check the day's special dish, and rate a meal through a feedback form.

Built as the **CSE326 – Internet Programming** project ("Hostel Mess Management & Feedback System").

✨ Features

- **Weekly timetable** – Monday to Sunday, each day with Breakfast, Lunch and Dinner cards
- **Day tabs without JavaScript** – tabs are built with hidden radio buttons and CSS sibling selectors (`:checked ~`)
- **Special of the Day** – a dessert/dish banner that changes with the selected day, with a short note on its nutrition
- **Feedback form** – meal dropdown, 5-star rating and a review box
- **Feedback summary** – average rating plus progress bars for Food Quality, Taste, Hygiene and Timeliness
- **Responsive layout** – works on desktop, tablet and mobile (breakpoints at 850px and 600px)
- **Sticky navbar** with smooth scrolling to each section
- **Keyboard accessible** – focus styles for the day tabs and submit button

 🛠️ Tech Stack

| Technology | Used for |
|------------|----------|
| HTML5 | Page structure, form, semantic sections |
| CSS3 | Layout (Flexbox and Grid), CSS variables, tabs, star rating, animations |
| SVG | Banner and meal images |

No JavaScript, frameworks or build tools are used.

📁 Project Structure

hostel-mess-menu/
├── index.html       # Page structure and menu content
├── style.css        # All styling, theme variables and CSS-only tab logic
├── banner.svg       # Hero banner image
├── breakfast.svg    # Breakfast card image
├── lunch.svg        # Lunch card image
├── dinner.svg       # Dinner card image
└── README.md

🧠 How the CSS-only Tabs Work

Seven hidden radio buttons sit at the top of `<body>`. Each day label in the tab bar points to one of them. When a radio is checked, CSS shows the matching panel using the general sibling selector:

css
#r-monday:checked ~ #timetable #panel-mon {
  display: block;
}

The same radio buttons also control which banner appears in the **Special of the Day** section, so the whole page stays in sync with the selected day without any script.

The star rating uses `flex-direction: row-reverse` so that hovering or selecting a star highlights all the stars before it.

🎨 Theme

The colour palette is defined as CSS variables in `:root` in `style.css` (teal primary with an orange accent). Change the variables there to restyle the whole site.

 ⚠️ Limitations

- The feedback form is front-end only. It does not store or send reviews anywhere, because there is no backend.
- The feedback summary values (4.2/5, 85%, etc.) are static sample data.
- The "Special of the Day" follows the day tab you select, not the real current date.

🔮 Possible Improvements

- Auto-select today's day using JavaScript
- Connect the feedback form to a backend or database
- Calculate the feedback summary from real submissions
- Add a dark mode
- Add veg/non-veg and allergen labels to dishes

created by:

**Srishti Singh, japjot kaur, Himanshi Verma**  
Lovely Professional University (LPU)  
CSE326 – Internet Programming Project
