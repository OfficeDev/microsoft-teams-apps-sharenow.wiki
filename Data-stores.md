The app uses the following datastore:

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

- **Azure Storage Account**
    - [TeamPostEntity] to store posts created by authors.
    - [TeamPreferenceEntity] to store preference details for different teams to send digest notification Monthly/Weekly.
    - [TeamTagEntity] to store tags information configured for different teams.
    - [UserPrivatePostEntity] to store posts added to user's private list.
    - [UserVoteEntity] to store user votes for posts.

## Storage account tables

**1. TeamPostEntity**

The table has the following rows:

|Attribute|Comment |
|--|--|
|PartitionKey| User Id of the user who created post.|
|RowKey| Post Id (GUID) - unique identifier for each created post.| 
|TimeStamp| Timestamp of actual record insertion (done by Azure).|
|ContentUrl| URL of the content (article).   **Max. Length**:400|
|CreatedByName| Name of the author who created the post.|
|CreatedDate| Date and time when the entry is created.| 
|Description| User entered post description value.    **Min. Length**:150   **Max. Length**:300 |
|IsRemoved| True if the post is deleted; act as a soft delete.|
|PostId| Post Id (GUID) - unique identifier for each created post (RowKey).|
|Tags| Semicolon separated tags entered by the user.  **Max. of 3 per post with Max. length of 20 chars per tag**| 
|Title| User entered post title value.  **Max. Length**:100|
|TotalVotes| Total number of likes received for a post by users.|
|Type| User selected value (type of post) from the dropdown list. For e.g. Yammer post, Community blog, etc.|
|UpdatedDate| Date and time when entry is updated.|
|UserId| Azure Active Directory id of author who created the post.|

**2. UserPrivatePostEntity**

The table has the following rows:

|Attribute|Comment |
|--|--|
|PartitionKey| User Id (GUID) - Unique Azure Active Directory id of user.|
|RowKey|Post Id (GUID) – Unique identifier for each created post. | 
|TimeStamp| Timestamp of actual record insertion (done by Azure).|
|CreatedByName| Name of user who added the post in his/her private list.|
|CreatedDate| Date and time when entry is created.|
|PostId|Post Id (GUID) – unique identifier for each created post. |
|UserId| User Id (GUID) - unique Azure Active Directory id of user.|

**3. UserVoteEntity**

The table has the following rows:

|Attribute|Comment |
|--|--|
|PartitionKey| User Id (GUID) - unique Azure Active Directory id of user.|
|RowKey |PostId Id (GUID) - unique identifier for each created post. | 
|TimeStamp| Timestamp of actual record insertion (done by Azure).|
|UserId| User Id (GUID) - unique Azure Active Directory id of user.|
|PostId| PostId Id (GUID) - unique identifier for each created post.|

**4. TeamPreferenceEntity**

The table has the following rows:

|Attribute|Comment |
|--|--|
|PartitionKey| Team Id for which preference needs to be saved.|
|RowKey| Channel Id - unique value for each Team where digest preference has configured.| 
|TimeStamp| Timestamp of actual record insertion (done by Azure).|
|CreatedDate| Date Time when entry is created by user in UTC format.|
|DigestFrequency| User selected value for digest frequency like Monthly/Weekly.|
|PreferenceId| Preference Id (GUID) - unique value for each Team preference.| 
|Tags|Semicolon separated tags selected by user. |
|TeamId| Channel Id - unique value for each Team where digest preference has configured.|
|UpdatedDate| Date and time when entry is updated by user in UTC format.|
|UpdatedByName| User name who updated the configured preference.|
|UpdatedByObjectId| Azure Active Directory id of last user who updated the configured preference.|

**5. TeamTagEntity**

The table has following rows:

|Attribute|Comment |
|--|--|
|PartitionKey| Team Id for which tags needs to be saved.|
|RowKey| Azure Active Directory id of user who configured the tags in team. | 
|TimeStamp|Timestamp of actual record insertion (done by Azure).|
|CreatedByName| User name who configured tags in team.|
|CreatedDate| Date and time when entry is created by user in UTC format.| 
|Tags| Semicolon separated tags selected by user.|
|TeamId| Unique value for each Team where tags has configured.|
|UserAadId| Azure Active Directory id of user who configured the tags in team.|