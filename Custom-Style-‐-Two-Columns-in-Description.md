Now we support ability to show data in two columns in a Description box when using wide screen display.

## Two-Column Layout (Image Left, Content Right)

Class: `or-layout-two-column`

**Description:** Creates a side-by-side layout with an image on the left and text content on the right. Automatically stacks on mobile devices.

**Example:**

```HTML

<div class="or-layout-two-column">
  <img src="/UserFiles/YourUsername/image.webp" height="800px" />
  <div>
    ### Your Heading
    
    Your content goes here. This pattern works great for:
    - Announcements with supporting visuals
    - Requirements with context images
    - Ceremonial or cultural descriptions
    - Any side-by-side presentation
  </div>
</div>

```

`or-layout-two-column` is a global style that is available to be used in Description within OpenRose Requirements. It's defined within following file

https://github.com/OpenRose/OpenRose/blob/main/OpenRose.Web/OpenRose.WebUI/wwwroot/css/markdown-styles.css



