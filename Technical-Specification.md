## Technical Specification of jquery.ime

### Input method definition

### Registering an input method

Input methods can be registered to jquery.ime by adding entries to $.ime.inputmethods. Even though any any input method can be loaded dynamically using `$.ime.register()` api, in order to display available input methods and its language association, we need information about all avallable input methods in jquery.ime.inputmethods.js

Following example shows how to map a set of input methods to a language.

```javascript
$.extend( $.ime.languages, {
	'bn': {
		autonym: 'বাংলা',
		inputmethods: ['bn-avro', 'bn-inscript', 'bn-nkb', 'bn-probhat']
	}
}
```
If user did not select any input methods for Bengali language, the first one from `inputmethods` array will be default input method.

The entries of `inputmethods` are ids for the input methods. And should be defined as keys in `$.ime.sources`.

```javascript
$.extend( $.ime.sources, {
	'bn-avro' : {
		name: 'Avro',
		source: 'rules/bn/bn-avro.js'
	},
	'bn-inscript' : {
		name: 'Inscript',
		source: 'rules/bn/bn-inscript.js'
	},
	'bn-nkb' : {
		name: 'National Keyboard',
		source: 'rules/bn/bn-nkb.js'
	},
	'bn-probhat' : {
		name: 'Probhat',
		source: 'rules/bn/bn-probhat.js'
	}
}
```

The `name` values will appear in the input method selector menu. `source` is the path to the input method definition file.

### Loading an input method dynamically
### Binding to editable elements
### input method and language preferences

## User Interface
### Input method selection
### Language Selection
### Persisting language and input method selection

