Skeleton loading, also known as skeleton screens or placeholders, is a user interface technique used to improve the perceived loading speed and overall user experience of a web or mobile application.

When implemented, skeleton loading displays a simplified version of the page layout, often in the form of wireframe shapes, before the actual content is loaded. These shapes resemble the structure of the page and provide a visual indication to the user that the page is loading.

As the content of the page loads, the wireframes are replaced with the actual content, providing the user with a sense of progress and reducing the perception of waiting time.

---

In my HTML file I've added `class="skeletonLoader"` to the elements that I want to use for the skeleton loading.
```html
<section>
    <img src="" alt="" />
    <div class="skeletonLoader"><div>
    <div>
        <h2 class="skeletonLoader"></h2>
        <p class="skeletonLoader"></p>
    </div>
</section>
```

All of the magic happens in the CSS file. I made a `background` that animates, this animation makes it look like something is loading.
```css
div.skeletonLoader,
p.skeletonLoader,
h2.skeletonLoader {
    background: linear-gradient(110deg, #ececec 8%, #f5f5f5 18%, #ececec 33%);
    background-size: 200% 100%;
    animation: 1.5s shine linear infinite;
}
@keyframes shine {
    to {
        background-position-x: -300%;
    }
}
```

In the JavaScript file I wrote function for adding and removing those skeleton loads, the `addSkeletonLoader` function gets called when data is being fetched and the `removeSkeletonLoader` function gets called when the fetched data is being displayed.
```javascript
const skeletonLoader = document.querySelectorAll('.skeletonLoader');

export const removeSkeletonLoader = () => {
    for (const loader of skeletonLoader) loader.classList.remove('skeletonLoader');
};
export const addSkeletonLoader = () => {
    for (const loader of skeletonLoader) loader.classList.add('skeletonLoader');
};
```