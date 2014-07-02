### Enabling Google Drive

Go to the Google APIs Console: https://console.developers.google.com/project. Select the project you want access enabled for, under APIs & Auth select the APIs node. Click the status button on the Drive API row, to enable access:

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/drive/1_enable_drive_api_access.png)

### Using Google Drive

Each operation requires an access token, which in the example(s) below, I am storing in :GOOGLE_ACCESS_TOKEN. Refer to the [Authorization](https://github.com/trent-/pl-gapi/wiki/Authorization) document for more information.

#### Add Folder

```sql
:P2_RETURN_FOLDER_ID :=
    gapi_drive_file.create_folder(
        p_folder_name       => :P2_NEW_FOLDER_NAME
      , p_access_token      => :GOOGLE_ACCESS_TOKEN);
```

#### Add File

```sql
declare

    type t_file_data is record (
        blob_content apex_application_files.blob_content%type
      , mime_type apex_application_files.mime_type%type
    );

    l_file t_file_data;

begin

    select blob_content, mime_type into l_file
    from apex_application_files
    where name = :P2_CREATE_FILE_BLOB;
    

    :P2_RETURN_FILE_ID :=
        gapi_drive_file.create_file(
            p_data          => l_file.blob_content
          , p_mime_type     => l_file.mime_type
          , p_file_name     => :P2_CREATE_TITLE
          , p_folder_id     => :P2_CREATE_FOLDER_ID
          , p_access_token  => :GOOGLE_ACCESS_TOKEN);
        

end;
```

#### Delete File

```sql
--Hard Delete
gapi_drive_file.delete_file(
    p_file_id           => :P2_DELETE_FILE_ID
  , p_access_token      => :GOOGLE_ACCESS_TOKEN);

--Soft Delete
gapi_drive_file.trash_file(
    p_file_id           => :P2_DELETE_FILE_ID
  , p_access_token      => :GOOGLE_ACCESS_TOKEN);

--Undo Soft delete
gapi_drive_file.untrash_file(
    p_file_id           => :P2_DELETE_FILE_ID
  , p_access_token      => :GOOGLE_ACCESS_TOKEN);
```