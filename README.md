# dropDown
A simple dropdown menu npm package, created as a project in Oding Project
### Usage 
Create a dropdown by instantiating Dropdown class

__For Example__ 
```javascript
    // A Node to be used as drop down
    const parentNode = document.querySelector('.drop-down')
    // Action Button
    const button = document.querySelector('.drop-down-btn') 
    // Function to invoke on Event
    function onSelectFunc (item) {
        console.log(item)
    }
    // Create dropdown
    const dropDown = new Dropdown(button, 'click', parentNode, [
        {label : 'Hello', value : 'hello'},
        {label : 'Odin', value :'odin'},
        {label : 'Odinite', value : 'odinite'},
        {label : 'Log Out', value : 'logout', disabled : true}
    ], {keyboardNavigation : true}, onSelectFunc)

    // Other functionalites provided by this class

    dropDown.removeItemNodeByValue('odinite')
    dropDown.addItemObject({label : 'FSO', value : 'fso', }, 'prepend')
    const close = document.querySelector('.close')
    close.addEventListener('click', () => {
        dropDown.close()
    })
    const open = document.querySelector('.open')
    open.addEventListener('click', () => {
        dropDown.open()
    })
    const clean = document.querySelector('.clean')
    clean.addEventListener('click', () => {
        dropDown.removeAllItems()
    })
```