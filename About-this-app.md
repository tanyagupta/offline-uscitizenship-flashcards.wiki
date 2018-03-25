# Background
This app was built as part of coursework for Udacity's Grow with Google Scholarship
![gwg](https://cdn-images-1.medium.com/max/800/1*4xthhznH--TzeiXiYhk5yA.png)
# Technologies used
## Backend
The backend from where information such as capitals, questions etc are derived is a sheets file, which is serving JSON data

## Progressive Web App
This is a progressive web app that is storing data about questions, answers, politicians, and capital and caching all relevant files

### Indexeddb
There is one database with three object stores: 
- politicians
- questions
- capitals
There are idb methods written to store and access data

### Service Workers
A service worker has been created and is running in the background when the app starts

### Cache API
The Cache API is storing assets such as:
- Fonts
- 404 and a "not cached" page
- Libraries
- Script file
- Manifest.json

The Cache api is used to delete unused caches

### Languages/Libraries/Frameworks
- Javascript
- jQuery
- HTML/CSS

### Hosting
Hosted on [Github pages](https://tanyagupta.github.io/citi-app-demo/index.html)