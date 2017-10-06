#### onBegining
This callback calls, before page rendered the "dropzone" form. Because component not posible create as **Nette\Application\UI\Multiplier**, in this callback you can set dynamicaly upload folder.
```php
$uploader->onBeginning[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader): void {
	$uploader->setFolder($this->getUserId());
};
```

#### onUpload
This callback calls, when file succesfully uploaded.
```php
$uploader->onUpload[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader, Nette\Http\FileUpload $file): void {
	...
};
```

#### onDownload
This callback calls, before file downloading.
```php
$uploader->onDownload[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader, string $file): void {
	...
};
```

#### onRemove
This callback calls, when file succesfully removed.
```php
$uploader->onRemove[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader, string $file): void {
	...
};
```