#### Template
```latte
<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8">
		<title>DropzoneUploader</title>
		<script type="text/javascript">
			{control dropzoneUploader:js}
		</script>
	</head>
	<body>
		<div>
			{control dropzoneUploader:form}
			{control dropzoneUploader:files}
		</div>
	</body>
</html>




```