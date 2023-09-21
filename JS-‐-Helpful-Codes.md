### To enable copy-paste in web browser

```function dontTreadOnMe(e) {
e. stoplmmediatepropagation ( )
}
document.addEventListener (
"paste",
dontTreadOnMe,
true
);
```