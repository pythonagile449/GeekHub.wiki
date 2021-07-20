### Our project using folowing editors:
* [django-ckeditor](https://github.com/django-ckeditor/django-ckeditor)
* [django-markdown-editor](https://github.com/agusmakmun/django-markdown-editor)

### Also we use html parser:
* [BeatufulSoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc.ru/)
***
### The project describes the following context processors for use in all templates:
`{{ hubs }}` all hubs of the site  
`{{ user_drafts_count }}` user draft counter  
`{{ user_published_articles_count }}` user posted articles count  
`{{ user_on_moderation_articles_count }}` user articles on moderation count  
`{{ articles_on_moderation_count }}` all articles on moderation count (for moderator instance)  
`{{ complaints_count }}` for user - his complaints count, for moderator - all complaints count  