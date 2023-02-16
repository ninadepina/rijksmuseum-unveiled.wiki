- [Link to the RijksData API](https://data.rijksmuseum.nl/object-metadata/api/)

## 👩🏼‍💻Fetching data
```javascript
const fetchData = async () => {

    // input used as search bar (it's value will be used to search with)
    const userInput = document.querySelector('input[name="search"]').value;
    if (userInput.length === 0) return;

    let data;
    // adding the users search result into the url
    const url = `https://www.rijksmuseum.nl/api/en/collection?key=RdKQCPfy&q=${userInput}`;

    try {
        // fetching the data
	data = await (await fetch(url)).json();

        // throwing an error if there are no search results
	if (data.artObjects.length === 0) throw new Error();
    } catch {
	console.log('error');
    }

    // calling the next function and giving it a parameter
    getData(data.artObjects);
};
```

## 👩🏼‍💻Getting data
```javascript 
const getData = (artObjects) => {
    
    // stops executing this function when there are no more items
    if (artObjects.length === 0) return;

    // created a new array with information from the API
    const artInfo = artObjects
	.map(({ webImage, longTitle, title, principalOrFirstMaker }) => ({
	    artImg: webImage,
	    artLongtitle: longTitle,
	    artTitle: title,
	    artArtist: principalOrFirstMaker
	}))

        // filtering out all the items without an image
	.filter((art) => art.artImg !== null);

    // calling the next function and giving it a parameter
    displayData(artInfo);
};
```

## 👩🏼‍💻Displaying data
```javascript
const displayData = (artInfo) => {
    const searchResultsContainer = document.querySelector('.mainContent > section:last-of-type');
    // create a list and add it to the already existing section
    const ul = document.createElement('ul');
    searchResultsContainer.appendChild(ul);

    artInfo.map((art) => {
        // creating the html lay-out and adding the data from the API
	const liArt = `
	    <a href="">
		<img src=${art.artImg.url + 1500} alt="${art.artLongtitle}" />
		<div>
		    <h2>${art.artTitle}</h2>
		    <p>${art.artArtist}</p>
		</div>
	    </a>
	`;

        // creating list items
	const li = document.createElement('li');

        // adding the html with API data to the list items
	li.innerHTML = liArt;

        // adding the list items to the list
	ul.appendChild(li);
    });
};
```
These functions will be executed when a user submits the form:
```javascript
searchForm.addEventListener('submit', (e) => {
    e.preventDefault();
    fetchData();
});
```

---

### Side note
I've added more javascript (removing old data on new search, error handling, etc.) to these files to improve the functionality. You can see the files [here](https://github.com/ninadepina/web-app-from-scratch-2223/tree/main/rijksmuseum/scripts/data)