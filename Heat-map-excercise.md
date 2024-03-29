# Clarity Setup and Project Setup

## Initial Setup
**Creating a Clarity Project:**
* I've created a new project in Microsoft Clarity, which is the first step in setting up heat mapping.
* I named  project  and provided the URL https://dgl123.jjose.imgd.ca/Refactor where Clarity will track user interactions.
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/9db7d603-a4bd-4488-939f-858625c322c0)

**Adding the Tracking Code:**
* To connect  website with Clarity, I embedded the provided JavaScript snippet into the header.php file of the website.
* This snippet is a tracking code that must be added to every page I want to track, usually by placing it in a common header file that is included across the site.

`<script type="text/javascript">`
    `(function(c,l,a,r,i,t,y){`
        `c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};`
        `t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;`
        `y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);`
    `})(window, document, "clarity", "script", "lnwq8sadlk");`
`</script>`

**Verifying the Installation:**

After adding the tracking script, I have verified that it's properly installed by checking the Clarity dashboard to see if it’s receiving data.

**Collecting User Data:**

With the tracking code in place, Clarity will start recording user sessions and generating heat maps based on clicks and scrolling behavior.

## Analyzing Session Recordings
I reviewed my lab partner's interactions with the website to gain insights into user engagement with various elements and tools on the site. After gathering this information, I allowed some time for Clarity to analyze the usage patterns and produce actionable intelligence.


## User Session
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/97c723a7-a9e1-483c-a309-505cf428e5c4)


The dashboard shows that no one is currently on the site, but two different people have visited it. They were all first-time visitors. The "Insights" part tells us that no one clicked out of frustration, there was one click that didn't do anything, and nobody scrolled too much or too fast. Also, people often went back to the previous page quickly, which might mean they didn't see what they were looking for.

## Popular pages
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/5f5a9d73-d198-4d8e-b50e-3e1dcda0780c)

## Smart Events
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/084caafc-621f-448e-a40e-3ac2be8dbef4)

This section is showing that in two-thirds of the visits to the website, people either filled out and submitted a form or logged in. One-third of the time, someone signed up for a new account. It's a quick way to see the main actions people are taking on the site.

## Recordings
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/3335a40e-5754-4f31-bdfa-f17a6f2d509c)
The user, identified as "1temht3" from Canada, using a Windows PC, started on the homepage of the "Chef's Mate" website, spent 32 minutes and 34 seconds on the site, clicked 6 times, and visited 7 pages. Their session ended on a profile page with the URL indicating a user ID of 12.

## Heat Maps
![Clarity_chiefmate_ClickMap-PC_03-28-2024 09_14 PM](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/7e77f0c7-77b2-4379-a6fa-457bc17ea80f)
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/8d6073d8-6ac2-4a73-a6a3-fa23db36aefb)
One appears to be a scroll heatmap from Microsoft Clarity, indicating how far users scroll down on the page and where they might stop and leave the page, known as the drop-off point.
 The login button is the "hot" area in your heatmap, this means that it's receiving a significant amount of clicks or attention from users. This can suggest that visitors to the website are interested in logging in to access more features or that they are returning users ready to engage with the site's content.

![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/78b99b08-aaa5-44fe-9c6b-072c2408c81c)
It's ranking elements by the most clicks they received. The "#password" field, "#username" field, and the "Login" button each received one click, accounting for one-third of the total clicks respectively. This indicates that in this recorded session, the user interacted with the login form, possibly attempting to access their account. Each element's number indicates its position in the sequence of interactions, suggesting that users likely first clicked the username field, then the password field, and finally the login button to submit their credentials.