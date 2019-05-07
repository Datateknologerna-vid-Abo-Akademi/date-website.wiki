# News specification

- Logged in user with adequate rights can create news with the following
specifications:
  1. News title
  2. Content
  3. Slug
- An administrator can publish/unpublish the event
- Anonymous and logged in users can view published events

## Data models

### Post

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
| title |CharField|max_length=255, blank=False|
| content |RichTextField|blank=True|
| author |[Member](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/wiki/Members#member)|__ForeignKey__|
| created_time |DateTimeField|default=timezone.now|
| published_time |DateTimeField|editable=False, null=True, blank=True|
| modified_time |DateTimeField|editable=False, null=True, blank=True|
| published |BooleanField|default=True|
| slug |SlugField|unique=True, allow_unicode=False,|