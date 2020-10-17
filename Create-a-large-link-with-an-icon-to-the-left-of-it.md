

This code creates the `Questions? Contact Us` link on the core site footer.

![Questions_Contact_Us.png](Questions_Contact_Us.png)

```html
<a id="questions-contact-us" href="/contact">Questions? Contact Us</a>
<style type="text/css">
a#questions-contact-us:before {
  content: "";
  display: block;
  background: url("https://res.starwarsccg.org/wp-content/uploads/2019/04/003.png") no-repeat;
  width: 58px;
  height: 58px;
  float: left;
  margin: 0 6px 0 0;
}
a#questions-contact-us,
a#questions-contact-us:visited,
a#questions-contact-us:active {
  color:#ffa74a;
  text-decoration: underline;
  font-size:24px;
  font-weight:700;
  font-family:Montserrat, sans-serif;
  font-style:normal;
}
a#questions-contact-us:hover {
  color:#ffffff;
  text-decoration: none;
  font-size:24px;
  font-weight:700;
  font-family:Montserrat, sans-serif;
  font-style:normal;
}
</style>
```