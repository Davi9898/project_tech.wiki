# Progressive Enhancement

I implemented progressive enhancement by implementing a check on the passwords if they are the same. An error will show when the passwords don't match during the register process. When javascript would get disabled for some reason the register progress would still work. The message would just not show up anymore.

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




# API
For the API i've chosen to im