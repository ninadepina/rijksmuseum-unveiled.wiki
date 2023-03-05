The Rijksmuseum API allows you to fetch data based on a whole bunch of options. One of those options, is getting data based on color. I tried doing this a couple of times, but I couldn't get it to work. In the same week Sanne asked a few people if they were able to fetch data based on color, because he thought that was a very cool feature and would look very cool when displayed. I talked to him about it for a few minutes and tried fetching the data again, but still couldn't get it to work. 

Two weeks later I stumbled across [this](https://www.rijksmuseum.nl/en/search?f=1&p=1&ps=12&st=Objects&ii=0) part of the Rijksmuseum website, were you're able to search for art and, most importantly, are able to filter on color. When filtering on a color, the window location changes:
```
https://www.rijksmuseum.nl/en/search?f=1&p=1&ps=12&imgonly=True&st=Objects&ii=0
``` 
becomes 
```
https://www.rijksmuseum.nl/en/search?f=1&p=1&ps=12&f.normalized32Colors.hex=+%23981313&imgonly=True&st=Objects
```

It adds `&f.normalized32Colors.hex=`. Which is the exact same syntax as the Rijksmuseum API says to use for fetching data on color. So I tried fetching the data from the API with the exact same color, and it worked! I learned that there were just a few colours that work, the colours that are used [here](https://www.rijksmuseum.nl/en/search?f=1&p=1&ps=12&st=Objects&ii=0). The API is caps lock sensitive, so make sure the hex values are in all caps. The API tells you to url-encode the `#`, so it becomes `%23`. For some reason this only works when fetching colors that only contain numbers, so I'd recommend changing `%23` to `%20%23` (now it miraculously always works!).

---

```javascript
    const fetchColorData = async (radioColorFilter) => {
    // radioColorFilter is the label that's been clicked
    // get the value of the corresponding input (make it all caps!)
    const radioValueColorFilter = document.querySelector(`#${radioColorFilter.htmlFor}`).value.toUpperCase();

    // get the container that's going to contain the art objects
    const allArtObjects = document.querySelector('section ul');
    // get the selected language from local storage
    const radioValueLanguage = localStorage.getItem('language');

    let data;

    // set the color of the loading animation to the selected color
    const colorFilterLoaderSquares = document.querySelectorAll('.colorFilter > div > div');
    colorFilterLoaderSquares.forEach((colorFilterLoaderSquare) => {
	colorFilterLoaderSquare.style.backgroundColor = `#${radioValueColorFilter}`;
    });

    // add a loading animation to the page
    addColorFilterLoader();

    // remove any existing art objects from the page
    if (allArtObjects) allArtObjects.remove();

    // construct the url with the selected language and color
    const url = `https://www.rijksmuseum.nl/api/${radioValueLanguage}/collection?key=RdKQCPfy&ps=100&imgonly=true&f.normalized32Colors.hex=%20%23${radioValueColorFilter}`;

    try {
        // fetch the data
	data = await (await fetch(url)).json();

        // remove the loading animation
	removeColorFilterLoader();

        // if there are no art objects, throw an error
	if (data.artObjects.length === 0) throw new Error();
    } catch {
	console.log('error');
    }
    // calling the next function and giving it a parameter
    getData(data.artObjects);
};
```