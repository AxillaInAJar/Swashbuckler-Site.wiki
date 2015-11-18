<html>
# How to add commands to terminal ~

* Open `js/run.js`.
* Make a function (call it whatever you please) with whatever you want to happen. jQuery supported.
* Sample:
```
function sample() { 
  alert("This is a test!");
}
```
* Ctrl+F for `c = [`.
* Add a string to this array, named whatever you want the command to be. Example: `"sample"`.
* ^ This will become `c = ["rain", "tom", "sample"];`.
* Ctrl+F for `switch(command) {`.
* Under that line it will have lines similar to: `c[0]: rain(); break;`
* Add `c[#]: sample(); break;`. # being the number in that array. Remember to count up from 0.
* ^ This will become `c[2]: sample(); break;`.
</html>