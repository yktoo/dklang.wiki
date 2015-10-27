## Simple
File: Examples\Simple_VCL\DKLang_Simple_VCL_Demo.dpr

Targets: VCL Win32 & Win64

This is a most simple example on how DKLang Package works. Only GUI elements are localized in this example.

Note that the ComboBox is loaded at the form's OnCreate event handler:

```pascal
  procedure TfMain.FormCreate(Sender: TObject);
  var i: Integer;
  begin
     // Scan for language files in the app directory and register them in the LangManager object
    LangManager.ScanForLangFiles(ExtractFileDir(ParamStr(0)), '*.lng', False);
     // Fill cbLanguage with available languages
    for i := 0 to LangManager.LanguageCount-1 do cbLanguage.Items.Add(LangManager.LanguageNames[i]);
     // Index=0 always means the default language
   cbLanguage.ItemIndex := 0; 
  end;
```


The chosen translation is applied at the ComboBox's OnChange event handler by setting the Language Manager's Language ID:


```pascal
  procedure TfMain.cbLanguageChange(Sender: TObject);
  var iIndex: Integer;
  begin
    iIndex := cbLanguage.ItemIndex;
    if iIndex<0 then iIndex := 0; // When there's no valid selection in cbLanguage we use the default language (Index=0)
    LangManager.LanguageID := LangManager.LanguageIDs[iIndex];
  end;
```


Notice that all controls used are Unicode-aware (provided the system font has support for the language). 

## Constants
File: Examples\Constants_FireMonkey_Desktop\DKLang_Constants_FMX_Desktop_Demo (FireMonkey - Win32, Win64, OSX)

File: Examples\Constants_FireMonkey_Mobile\DKLang_Constants_FMX_Mobile_Demo (FireMonkey - Android, iOS)

File: Examples\Constants_VCL\DKLang_Constants_VCL_Demo (VCL - Win32, Win64)

This is a little bit more advanced example on DKLang Package usage.

When you click the Test button, a message is displayed with the text taken from a constant. You can edit the project constants ONLY by using Project | Edit project constants... menu item. Don't edit the .dklang file directly as its contents is generated and updated automatically!

Notice the constant resource link directive in the project source file (.dpr):

 ```pascal   
    {$R *.dkl_const.res}
```

The translation for a constant is retrieved by calling DKLangConstW():

```pascal
    ...               
      sMsg := DKLangConstW('STestMessage');
      sCaption := DKLangConstW('SMessageCaption');
    ...
```

## Frames
File: Examples\Frames_VCL\DKLang_Frames_VCL_Demo.dpr (VCL - Win32, Win64)


This is a basic example on how you use frames with DKLang Package. The three frames are translated from a single language file section. This is achieved by assigning the SectionName property in the base frame class (TfrFontSettings) so all three its descendants (inlined in the main form) also have the same value for SectionName. This way all tree frames are associated with the same translation.

This is only one of four possible methods of translating frames.

The second method would use empty value for SectionName thus causing the section to bear name frFontSettings; for the inlined frame to be translated automatically, the frame component should be named the same, ie. frFontSettings. Obviously, this allows for having only one instance of a frame on a form.

The third method assumes you turn off autosaving (exclude dklcoAutoSaveLangSource from lcMain.Options) in the base frame class, but turning it back on in the inlined descendant frames. This way you can have several frame instances on a form, but each frame is translated separately. Do not forget to exclude frame properties from form's language controller (inspect this fMain.lcMain.IgnoreList to learn how you do it).

And finally you can have no controller at all in the base frame, but rather serve all the form component hierarchy, including inlined frames' components, with the only form's controller. This way you also can have several frame instances with each property translated separately.

It's up to you to decide which method is more suitable for your needs; you can use different methods in a project.

Also this example demonstrates project constants usage. 

## MDI
File: Examples\MDI_VCL\DKLang_MDI_VCL_Demo.dpr (VCL - Win32, Win64)

This is a simple example on using DKLang Package in an MDI application. While it seems to be a quite general task, there's a trick to make it live.

The point is that each MDI child is created owned by the parent form (fMain). VCL requires that all owned components have unique names across their owner, so you would never be able to have two (or more) instances of a form owned by fMain if they aren't renamed.

VCL offers a cheap solution for this: it renames the second instance of fMDIChild to fMDIChild_1, third to fMDIChild_2 and so on.

But we want all of the forms being translated from the same section of the language file, don't we? So our answer to VCL's behaviour is that we set fMDIChild.lcMain.SectionName to 'fMDIChild', and now that works. 

## Notepad
File: Examples\Notepad_VCL\DKLang_Notepad_VCL_Demo.dpr (VCL - Win32, Win64)

This is a more functional example of a localizable application written in the spirit of Windows Notepad. 

## Resource
File: Examples\Resource_FireMonkey_Mobile\DKLang_Resource_FMX_Mobile_Demo.dpr (FireMonkey - Android, iOS)

File: Examples\Resource_VCL\DKLang_Resource_VCL_Demo.dpr (VCL - Win32, Win64)

This is an example on using the DKLang Package with language files stored in the application's resources.

The supplied LangFiles.rc file is a source resource script. Being compiled with Borland Resource Compiler, brcc32.exe (found in Delphi's Bin directory), it produces a corresponding resource binary, LangFiles.res.

The latter is linked into the application using the $R directive located at Main.pas:

```pascal
    ...

    implementation

    {$R *.dfm}
    {$R LangFiles.res}

    ...
```

The resource-based translations are not discoverable by the Language Manager, so they need to be registered explicitly, in this case at the form's OnCreate event handler:

```pascal   
    procedure TfMain.FormCreate(Sender: TObject);
    var i: Integer;
    begin
       // Fill in the 'statically included' languages
      LangManager.RegisterLangResource(HInstance, 'LNG_RUSSIAN', 1049);
      LangManager.RegisterLangResource(HInstance, 'LNG_GERMAN',  1031);
    ...
```    

Note that you can also keep using the conventional method of scanning for .lng files in conjunction with having some language files residing in the executable's resources. 

## Embedded
File: Examples\Embedded_FireMonkey_Mobile\DKLang_Embedded_FMX_Mobile_Demo.dpr (FireMonkey - Android, iOS)

File: Examples\Embedded_VCL\DKLang_Embedded_VCL_Demo.dpr (VCL - Win32, Win64)

This example uses the TDKLTranslationsStorage component to store the translations. TDKLTranslationsStorage auto-registers its translations when it is first created, so there is no need to scan for translation files or manually register them. TDKLTranslationsStorage should be placed on either the main form or on a data module that gets created first so that the translations are available at start up. If TDKLTranslationsStorage is used on a form that is not yet created the translations will not be available.

The TDKLTranslationsStorage.Translations property has a design time editor for importing and managing translations.   

## Local File Storage
File: Examples\LocalFileStorage_FireMonkey_Mobile\DKLang_LocalFileStorage_FMX_Mobile_Demo.dpr (FireMonkey - Android, iOS)

This example uses file-based storage of translations stored in the preferred location for mobile apps. The translation files are added by including them with the Deployment Manager via Projects|Deployment set the remote path based on the platform:

  * iOS:     Startup\Documents\
  * android: assets\internal\

Scan the local documents folder to discover the included translations: 


```pascal
    // Scan for language files in the local documents directory and register them in the Language Manager
    LangManager.ScanForLangFiles(TPath.GetDocumentsPath, '*.lng', False);
```

