# Archive specification

- For test purposes anonymous users can access images (bilder) regardless of their status. Only authenticated users with adequate rights can add collections and edit existing collections.
  1. uploaded images goes through a function so we can easily host pictures on a different service. All images are also compressed for minimal space usage. (not tested 100%)
  2. only users in group “fotograf” has rights to edit and upload images.
  3. only users in group “styrelse” has right to edit and upload documents.
- Only authenticated users can access documents section.
- A collection can only be created empty through the admin panel, removing all images through the edit page will remove corresponding collection.
- Custom filters have been used to display images in a modern way.

## Data models

### TYPE_CHOICES
- 'Pictures'
- 'Documents'

### Collection

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
| title |CharField|max_length=250|
| type |CharField|[TYPE_CHOICES](#type_choices)|
| pub_date |DateTimeField|default=datetime.datetime.now, null=True|

### Picture

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
| collection |[Collection](#collection)|__ForeignKey__|
| image |ImageField|upload_to=upload_to|
|favorite|BooleanField|default=False|

### Document

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
| collection |[Collection](#collection)|__ForeignKey__|
| title |CharField|max_length=250|
| document |FileField|upload_to=upload_to|