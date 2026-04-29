# Pelican issue reproduction

Minimum reproduction for [getpelican/pelican#3596][a]

[a]: https://github.com/getpelican/pelican/issues/3596

## Works on 4.11.0.post0

```
> uv run --with pelican==4.11.0.post0 pelican
[09:06:27] WARNING  Feeds generated without SITEURL set properly may not be valid                                                                                                          settings.py:679
           WARNING  No timezone information specified in the settings. Assuming your timezone is UTC for feed generation. Check                                                            settings.py:684
                    https://docs.getpelican.com/en/latest/settings.html#TIMEZONE for more information                                                                                                     
Done: Processed 1 article, 0 drafts, 0 hidden articles, 0 pages, 0 hidden pages and 0 draft pages in 0.09 seconds.
```

## Breaks on 4.12.0

```
> uv run --with pelican==4.12.0 pelican      
[09:07:23] WARNING  Feeds generated without SITEURL or FEED_DOMAIN set properly may not be valid                                                                                           settings.py:688
           WARNING  No timezone information specified in the settings. Assuming your timezone is UTC for feed generation. Check                                                            settings.py:694
                    https://docs.getpelican.com/en/latest/settings.html#TIMEZONE for more information                                                                                                     
           CRITICAL UndefinedError: 'pelican.contents.Article object' has no attribute 'category'                                                                                          __init__.py:683
                    Traceback (most recent call last):                                                                                                                                                    
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\__init__.py", line 679, in main                                    
                        pelican.run()                                                                                                                                                                     
                        ~~~~~~~~~~~^^                                                                                                                                                                     
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\__init__.py", line 143, in run                                     
                        p.generate_output(writer)                                                                                                                                                         
                        ~~~~~~~~~~~~~~~~~^^^^^^^^                                                                                                                                                         
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\generators.py", line 881, in generate_output                       
                        self.generate_pages(writer)                                                                                                                                                       
                        ~~~~~~~~~~~~~~~~~~~^^^^^^^^                                                                                                                                                       
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\generators.py", line 683, in generate_pages                        
                        self.generate_articles(write)                                                                                                                                                     
                        ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^                                                                                                                                                     
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\generators.py", line 511, in generate_articles                     
                        write(                                                                                                                                                                            
                        ~~~~~^                                                                                                                                                                            
                            article.save_as,                                                                                                                                                              
                            ^^^^^^^^^^^^^^^^                                                                                                                                                              
                        ...<6 lines>...                                                                                                                                                                   
                            blog=True,                                                                                                                                                                    
                            ^^^^^^^^^^                                                                                                                                                                    
                        )                                                                                                                                                                                 
                        ^                                                                                                                                                                                 
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\writers.py", line 298, in write_file                               
                        _write_file(template, localcontext, self.output_path, name, override_output)                                                                                                      
                        ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                                                                                                      
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\writers.py", line 222, in _write_file                              
                        output = template.render(localcontext)                                                                                                                                            
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\jinja2\environment.py", line 1295, in render                               
                        self.environment.handle_exception()                                                                                                                                               
                        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^                                                                                                                                               
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\jinja2\environment.py", line 942, in handle_exception                      
                        raise rewrite_traceback_stack(source=source)                                                                                                                                      
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\themes\notmyidea\templates\article.html", line 1,                  
                    in top-level template code                                                                                                                                                            
                        {% extends "base.html" %}                                                                                                                                                         
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\themes\notmyidea\templates\base.html", line 40, in                 
                    top-level template code                                                                                                                                                               
                        {% block content %}                                                                                                                                                               
                        ^^^^^^^^^                                                                                                                                                                         
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\themes\notmyidea\templates\article.html", line 30,                 
                    in block 'content'                                                                                                                                                                    
                        {% include 'article_infos.html' %}                                                                                                                                                
                        ^^^^^^^^^^^^^^^^^                                                                                                                                                                 
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\pelican\themes\notmyidea\templates\article_infos.html",                    
                    line 19, in top-level template code                                                                                                                                                   
                        <p>In <a href="{{ SITEURL }}/{{ article.category.url }}">{{ article.category }}</a>.</p>                                                                                          
                        ^^^^^^^^^^^^^^^^^                                                                                                                                                                 
                      File "C:\Users\william.jackson\AppData\Local\uv\cache\archive-v0\XSYeDp7aph95o2dxC-H_m\Lib\site-packages\jinja2\environment.py", line 490, in getattr                               
                        return getattr(obj, attribute)                                                                                                                                                    
                    jinja2.exceptions.UndefinedError: 'pelican.contents.Article object' has no attribute 'category'     
```