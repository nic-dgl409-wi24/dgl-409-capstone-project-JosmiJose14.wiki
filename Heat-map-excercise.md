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
