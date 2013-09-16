### 1. How do we enable RTL (Right-to-Left) writing ?

#### As an enduser.
##### Firefox
* Press ```Ctrl```+```Shift```+```X``` ( for Mac it would be ```Option```+```Shift```+```X``` )

##### Chrome
* RTLing individual ```textfield```/```textarea```/```contenteditable```.
	* Right Click > Choose **Writing Direction** > Choose **Right to Left**. See attached screenshot below.
	![screen shot 2013-09-14 at 6 09 23 pm](https://f.cloud.github.com/assets/738746/1143408/f42f5ffe-1d3a-11e3-81ab-ab502cf29d75.png)


##### Safari
##### IE

#### As a developer
Quickest way to enable your page to to support RTL writing is adding ```dir="rtl"``` attribute in ```body``` tag. You page would looks something like this after the attribute has been added.

```html
<body dir="rtl">
... rest of the body
</body>
```