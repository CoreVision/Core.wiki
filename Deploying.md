It is necessary to add this information to the publish file:

` <PropertyGroup>`
    `<PipelineCollectFilesPhaseDependsOn>IncludeFiles;;</PipelineCollectFilesPhaseDependsOn>`
  `</PropertyGroup>`
  `<Target Name="IncludeFiles">`
    `<Message Text="Inside of Include Files" Importance="high" />`
    `<ItemGroup>`
      `<_ThemeFiles Include="$(MSBuildThisFileDirectory)..\..\Themes\**\*" />`
      `<FilesForPackagingFromProject Include="%(_ThemeFiles.Identity)">`
        `<DestinationRelativePath>Themes\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>`
      `</FilesForPackagingFromProject>`
    `</ItemGroup>`
    `<ItemGroup>`
      `<_ModulesFiles Include="$(MSBuildThisFileDirectory)..\..\Modules\**\*" />`
      `<FilesForPackagingFromProject Include="%(_ModulesFiles.Identity)">`
        `<DestinationRelativePath>Modules\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>`
      `</FilesForPackagingFromProject>`
    `</ItemGroup>`
    `<ItemGroup>`
      `<_CoreFiles Include="$(MSBuildThisFileDirectory)..\..\Core\**\*" />`
      `<FilesForPackagingFromProject Include="%(_CoreFiles.Identity)">`
        `<DestinationRelativePath>Core\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>`
      `</FilesForPackagingFromProject>`
    `</ItemGroup>`

  `</Target>`