This Powershell module will help you manage file upload on your SharePoint Site. 
This module relies on an XML Configuration file describing the list and location of file to be uploaded.

## XML File Structure
```XML
<?xml version="1.0" encoding="utf-8"?>
<FilesUpload>
	<File Name="fileA.master" SourceFolder="PhysicalPath\MPs" TargetLibrary="Master Page Gallery" TargetFolder="CustomFolder"></File>
	<File Name="fileA.html" SourceFolder="PhysicalPath\MPs" TargetLibrary="Master Page Gallery" TargetFolder="CustomFolder"></File>
	<File Name="fileName.extension" SourceFolder="PhysicalPath\Folder" TargetLibrary="Name of the library" TargetFolder="If any CustomFolder"></File>
</FilesUpload>
```

## Upload files on site using browseFilesAndFoldersToUpload()
To ensure that these files are uploaded, you need to call browseFilesAndFoldersToUpload().
This function will browse and parse the SPFileUploader.xml and initiate the upload of all referenced files into the right location (library, folder, subfolder, ...) on site siteURL.

```Powershell
Import-Module "pathTo_ModuleFolder\SPHelpers\SPHelpers.psm1"
Import-Module "pathTo_ModuleFolder\SPFileUploader\SPFileUploader.psm1"
# Configuration file 'SPFileUploader.xml'
$fileToUploadFilePath = "pathTo_ConfigFile\SPFileUploader.xml"
# Location of the file to be uploaded
$fileToUploadLocation = "pathTo_SourceFolder\SPFileUploader\"
if(Test-Path $fileToUploadFilePath)
{
  $uploadFilesXML = LoadXMLFile -xmlPath  $fileToUploadFilePath
  if($uploadFilesXML -ne $null -and $uploadFilesXML.HasChildNodes)
  {
    browseFilesAndFoldersToUpload -siteURL $siteURL -sourceFolderPath $fileToUploadLocation -uploadFilesXML $uploadFilesXML 
  }
  else
  {
    Write-Warning "XML File for <SPFileUploader> is empty." 
  }
}
else
{
  Write-Warning "XML File for <SPFileUploader> does not exist."
}
```
