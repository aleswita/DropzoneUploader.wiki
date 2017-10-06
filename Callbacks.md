#### onBegining
This callback call, when page rendered the "dropzone" form. Because component not posible create as **Nette\Application\UI\Multiplier**, in this callback you can set dynamicaly upload folder.
```php
$uploader->onBeginning[] = function (\AlesWita\DropzoneUploader\DropzoneUploader $uploader): void {
	$uploader->setFolder($this->getUserId());
};
```

#### onUpload

#### onDownload

#### onRemove