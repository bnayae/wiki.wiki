# Container

- [Tutorial](https://www.youtube.com/watch?v=ypN-Uwshc5M)

# CSS Grid

## Docs:

- [Intro](https://css-tricks.com/snippets/css/complete-guide-grid/)  
- [Samples](https://www.w3schools.com/css/css_grid.asp)

## Floating Pattern

- `grid-template-columns: repeat(auto-fit, minMax(10rem, max-content));`
- `grid-template-columns: repeat(auto-fill, minMax(30rem, max-content));`
- `grid-template-columns: repeat(auto-fit, 30rem);`


```ts
export const WChoices = styled(WChoicesRaw)`
  display: grid;
  grid-template-columns: repeat(auto-fill, minMax(30rem, max-content));
  max-width: '92vw';
  justify-content: center;
`;
```
## Min Max Content

- [Min content](https://mastery.games/post/grid-track-options/#min-content)

The min-content option tells the track to take up as little space as possible while still avoiding overflow for any of the grid items in that row or column.

```js
.container {
  display: grid;
  grid-template-columns: min-content 1fr;
}
```
## SVG to CSS-Grid 

- Raw component: wrap the SVG within a div & attach the div to the grid

```js
// ComponentRaw.ts
<div className={className}>
  <WText1 className="title">{title()}</WText1>

  {/* wrap SVG within a div, this is important */}
  <div className="image-area">
    <SadMan className="image" />
  </div>

  <WText4 className="subTitle">{title()}</WText4>
</div>
```

- Styled component: 
  - Set the image area with 'fr' units
  - It's important to the component height (when the SVG area use 'fr' units)
  - Either the height or the width should be auto while the other aspect should be percentage
  - Stretch the wrapper to the grid

```js
  display: grid;
  // It's important to the component height when the SVG area use 'fr' units
  min-height: ${`calc(100vh - ${ThemeConstants.TopBar.Mobile.Height})`};
  grid-template-areas:
      '.   .    .'
      '. title .'
      '. image .'
      '. subtitle .'
      '.   .        .';
  grid-template-columns: 4rem auto 4rem;
  // set the image area with 'fr' units
  grid-template-rows: 6rem auto 1fr auto 6rem;

  // wrapper div
  .image-area {
    grid-area: image;
    display: grid;
    // stretch the wrapper to the grid
    align-self: stretch;
    justify-items: center;
    .image {
      // either the height or the width should be auto while the other aspect should be percentage
      width: auto;
      height: 100%;
      max-width: 100%;
    }
  }

  .title {
    grid-area: title;
  }

  .subtitle {
    grid-area: subtitle;
  }
```

# More

[CSS Grid Track Options](https://mastery.games/post/grid-track-options/)

[CSS Grid Gotchas And Stumbling Blocks](https://www.smashingmagazine.com/2017/09/css-grid-gotchas-stumbling-blocks/)

[css-grid](https://hackernoon.com/how-css-grid-beats-bootstrap-85d5881cf163)
![image.png](/.attachments/image-08a95fc6-250e-40f0-ab7c-fddd3e5aa515.png)

[css-grid course](https://scrimba.com/p/pWqLHa/cg9PpTb)

[Things I’ve Learned About CSS Grid Layout](https://css-tricks.com/things-ive-learned-css-grid-layout/)

## [Floating items](/Weknow-Knowledge/Technologies/UI-&-UX/Layout-&-Styling/CSS%2DGrid/Floating-items)
![image.png](/.attachments/image-c250bab3-823d-4d81-9277-5866b9f5954e.png =x250)