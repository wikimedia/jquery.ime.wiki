### How do we enable RTL (Right-to-Left) writing ?

#### As an enduser.
- Firefox
	* Press ```Ctrl```+```Shift```+```X```, on Mac it would be ```Option```+```Shift```+```X```
- Chrome
- Safari
- IE

#### As a developer
Quickest way to enable your page to to support RTL writing is adding ```dir="rtl"``` attribute in ```body``` tag. You page would looks something like this after the attribute has been added.

```html
<body dir="rtl">
... rest of the body
</body>
```