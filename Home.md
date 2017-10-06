## Basic usage

#### Config
```neon
extensions:
	dropzoneUploader: AlesWita\DropzoneUploader\Extension

dropzoneUploader:
	dropzoneTemplate: ::constant(AlesWita\DropzoneUploader\Factory::BOOTSTRAP_V4_TEMPLATE)
	uploadDriver:
		driver: AlesWita\DropzoneUploader\UploadDriver\Move
		settings:
			dir: my_dir
	settings:
		maxFilesize: 1mb
		acceptedFiles:
			- application/vnd.ms-excel
			- application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
		addRemoveLinks: true
	messages:
		dictDefaultMessage: 'Drag & drop files!'
```

#### Presenter
```php
use AlesWita;
use Nette;


final class DropzonePresenter extends Nette\Application\UI\Presenter
{
	/** @var AlesWita\DropzoneUploader\Factory @inject */
	public $dropzoneFactory;

	...
	...

	/**
	 * @return AlesWita\DropzoneUploader\DropzoneUploader
	 */
	protected function createComponentDropzoneForm(): AlesWita\DropzoneUploader\DropzoneUploader 
	{
		$uploader = $this->dropzoneFactory->getDropzoneUploader();

		$uploader->onBeginning[] = function (AlesWita\DropzoneUploader\DropzoneUploader $uploader): void {
			$uploader->setFolder('foo');
		};

		return $uploader;
	}
}
```

#### Template
```latte
{control dropzoneForm}
```