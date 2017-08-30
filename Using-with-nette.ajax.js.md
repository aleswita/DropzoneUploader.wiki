#### Template
```latte
$.nette.ext({
	load: function(xhr, settings) {
		{control dropzoneUploader:js}
		Dropzone.discover();
	},
});
$.nette.init();
```