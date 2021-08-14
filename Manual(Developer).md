# Structure:
## Diagram:
![interface.jpg](https://github.com/TimKral5/kingsoft-package-manager/blob/master/interface.jpg)
## Json:

<!--Package Registry File-->

<details>
   <summary>PackageRegistryFile</summary>
   <pre><code>{
   "ServerName":"Example Server",
   "Entrees":[
      {
         "Id": "pack-id-1",
         "Author": "Author Name_1",
         "Description": "Description_1",
         "PackageFileUri": "LinkToPackageFile_1"
      },
      {
         "Id": "pack-id-2",
         "Author": "Author Name_2",
         "Description": "Description_2",
         "PackageFileUri": "LinkToPackageFile_2"
      }
   ]
}</code></pre>
</details>

<!--Package File-->

<details>
   <summary>PackageFile</summary>
   <pre><code>{
   "Action":[   /**/
      {
         "Type": "download",
         "Uri": "http://source.com/source.file",
         "Path": "{Current}/target-path"
      },
      {
         "Type": "unzip",
         "Path": "{Current}/target.zip"
         "Path2": "{Current}/target-directory"
      }
   ]
}</code></pre>
</details>