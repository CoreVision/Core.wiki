It is necessary to add this information to the publish file:

  <ItemGroup>
    <MSDeployParameterValue Include="$(DeployParameterPrefix)DefaultConnection-Web.config Connection String">
      <ParameterValue>Server=tcp:compeon.database.windows.net,1433;Data Source=compeon.database.windows.net;Initial Catalog=test-compeon-leasesolutions;Persist Security Info=False;User ID=compeon-admin;Password=SRGRc9Z9iijRCJuQADOf;MultipleActiveResultSets=True;Connection Timeout=30;</ParameterValue>
    </MSDeployParameterValue>
  </ItemGroup>
  <PropertyGroup>
    <PipelineCollectFilesPhaseDependsOn>Themes;;</PipelineCollectFilesPhaseDependsOn>
  </PropertyGroup>
  <Target Name="Themes">
    <Message Text="Inside of Themes" Importance="high" />
    <ItemGroup>
      <_ThemeFiles Include="$(MSBuildThisFileDirectory)..\..\Themes\**\*" />
      <FilesForPackagingFromProject Include="%(_ThemeFiles.Identity)">
        <DestinationRelativePath>Themes\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>
      </FilesForPackagingFromProject>
    </ItemGroup>
    <ItemGroup>
      <_ModulesFiles Include="$(MSBuildThisFileDirectory)..\..\Modules\**\*" />
      <FilesForPackagingFromProject Include="%(_ModulesFiles.Identity)">
        <DestinationRelativePath>Modules\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>
      </FilesForPackagingFromProject>
    </ItemGroup>
    <ItemGroup>
      <_CoreFiles Include="$(MSBuildThisFileDirectory)..\..\Core\**\*" />
      <FilesForPackagingFromProject Include="%(_CoreFiles.Identity)">
        <DestinationRelativePath>Core\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>
      </FilesForPackagingFromProject>
    </ItemGroup>

  </Target>
