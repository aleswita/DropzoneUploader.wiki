#### onBegining
This callback call, before page rendered the "dropzone" form. Because component not posible create as **Nette\Application\UI\Multiplier**, in this callback you can set dynamicaly upload folder.
```php
$uploader->onBeginning[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader): void {
	$uploader->setFolder($this->getUserId());
};
```

#### onUpload
This callback call, when file succesfully uploaded.
```php
$uploader->onUpload[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader, Nette\Http\FileUpload $file): void {
	...
};
```

#### onDownload

#### onRemove