# Progressive Enhancement

I implemented progressive enhancement by implementing a check on the passwords if they are the same. This gives a better client-side experience. An error will show when the passwords don't match during the register process. When javascript would get disabled for some reason the register progress would still work. The message would just not show up anymore.

```
if(document.getElementById('password2')){
document.getElementById('password2').addEventListener('keyup', checkPasswords)
}

function checkPasswords() {
    
    let password1 = document.getElementById('password').value;
    let password2 = document.getElementById('password2').value;
    
    if ( password1.length < password2.length ){
        return
    }
    if ( password1 === password2 ){
        document.getElementById('password-error').style.display='none'
        return
    }
    
    document.getElementById('password-error').style.display='block'
}
```
This would be the code to implement a strategy like this. Below you can see how the error message looks.
![image](https://user-images.githubusercontent.com/76910947/163261203-e6d3b051-a694-47ce-85c1-8f6a791fbb2b.png)

All forms also have a required attribute which give them a fallback feature. If the form doesnt get filled in an error message will pop-up telling the user the form has to be filled in.
```
<input
            type="text"
            id="name"
            name="name"
            placeholder="Enter Name"
            value="<%= typeof name != 'undefined' ? name : '' %>"
            required
          />
```
![image](https://user-images.githubusercontent.com/76910947/163263317-53b0d65d-15bf-438b-84b6-67677640916a.png)


# API
For the API i've chosen to implement the pokeapi API. Because i've made a gaming matching application I wanted to implement something with games. Each time when a user enters their dashboard. The dashboard will present a random pokemon to them. You might even learn some new ones!
 
![image](https://user-images.githubusercontent.com/76910947/163263540-3f23c633-d010-401b-9905-8c2d0e8de731.png)

I've fetched this API with Javascript to make it work:
```
const DataApi = {
    url: 'https://pokeapi.co/api/v2/',
    type: 'pokemon',
    id: Math.floor(Math.random() * 700),
}
const {url, type, id} = DataApi
const UrlApi = `${url}${type}/${id}`

fetch(UrlApi)
    .then( (data) => data.json())
    .then( (pokemon) => DomManipulatie(pokemon) )

const DomManipulatie = (data) => {
    const html = `
    <div class="name">${data.name}</div>
    <img src=${data.sprites.front_default}>
    `

    if(document.querySelector('.pokemon')){
        const pokemonDiv = document.querySelector('.pokemon')
        pokemonDiv.innerHTML = html
    }
}
```
## Conclusion
You should always try to implement progressive enhancement in your feature to increase the usability of your application.

**For some reason I didn't get feedback on my last version of the application. **