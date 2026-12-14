♡ Her Path Forward

A one-stop resource website for women in recovery in Las Vegas, Nevada.

Her Path Forward brings women's recovery meetings, local recovery centers, community resources and a map together on one page. Finding support takes a few clicks instead of a dozen separate searches.

🔗 Live site: tina2026brown.github.io/her-path-forward

Her Path Forward homepage

Features
Searchable meeting directory. Women's recovery meetings are organized by day of the week. A live search box filters meetings as you type, by day, name or neighborhood, and shows a friendly message when nothing matches.

Las Vegas recovery centers. Each center has a short description, its address, phone number and a link to its website.

Community resources. Links for housing assistance, employment help and other recovery support services.

Online meetings. Zoom links let people join virtual meetings straight from the page.

Interactive map. An embedded Google Map shows recovery centers across the Las Vegas area.

"Give Me Encouragement" button. Shows a random uplifting message each time it's clicked.

Responsive design. The layout adjusts to work on phones, tablets and desktops.

One-page navigation. Header links jump straight to Meetings, Recovery Centers, Resources and Map.


Built With
HTML5. Semantic structure using header, nav, section and footer.

CSS3. Flexbox layouts, a media query for mobile screens, and custom styling.

JavaScript (vanilla). DOM manipulation and event listeners for the live meeting search and the random encouragement messages.

Google Maps Embed. The interactive location map.

How It Works
Meeting search. 
An input event listener reads the search text, compares it to the text of each meeting card, and shows or hides each card to match. It counts the matches so it can show a "No meetings found" message when there are none.

Encouragement button.
A click event listener uses Math.random() to pick a message from an array and puts it on the page with textContent.
