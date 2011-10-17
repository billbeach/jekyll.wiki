Jekyll allows you to concoct your sites in any way you can dream up. The following is a list of the currently supported configuration options. These can all be specified by creating a @_config.yml@ file in your site's root directory. There are also flags for the @jekyll@ executable which are described below next to their respective configuration options. The order of precedence for conflicting settings is this:

# Command-line flags
# Configuration file settings
# Defaults

h2. Configuration Settings

| *Setting* | *Config* | *Flag* | *Description* |
| Regeneration | <pre>auto: [boolean]</pre> | @--no-auto --auto@ | Enables or disables Jekyll from recreating the site when files are modified. |
| Local Server | <pre>server: [boolean]</pre> | @--server@ | Fires up a server that will host your _site directory |
| Local Server Port | <pre>server_port: [integer]</pre> | @--server [port]@ | Changes the port that the Jekyll server will run on |
| Base URL | <pre>baseurl: [BASE_URL]</pre> | @--base-url [url]@ | Serve website from a given base URL |
| Site Destination | <pre>destination: [dir]</pre> | <pre>jekyll [dest]</pre> | Changes the directory where Jekyll will write files to |
| Site Source | <pre>source: [dir]</pre> | <pre>jekyll [source] [dest]</pre> | Changes the directory where Jekyll will look to transform files |
| Markdown | <pre>markdown: [engine]</pre> | @--rdiscount@ or @--kramdown@ | Uses RDiscount or [engine] instead of Maruku. |
| Pygments | <pre>pygments: [boolean]</pre> | @--pygments@ | Enables highlight tag with Pygments. |
| LSI | <pre>lsi: [boolean]</pre> | @--lsi@ | Produces an index for related posts. |
| Permalink | <pre>permalink: [style]</pre> | @--permalink=[style]@ | Controls the URLs that posts are generated with. Please refer to the [[Permalinks]] page for more info. |
| Pagination| <pre>paginate: [per_page]</pre> | @--paginate [per_page]@ | Splits your posts up over multiple subdirectories called "page2", "page3", ... "pageN" |
| Exclude | <pre>exclude: [dir1, file1, dir2]</pre> | | A list of directories and files to exclude from the conversion |
| Limit Posts | <pre>limit_posts: [max_posts]</pre> | <pre> @--limit_posts=[max_posts]@</pre> | Limits the number of posts to parse and publish |

h2. Default Configuration

**Note** &mdash; You cannot use spaces in configuration files. This will either lead to parsing errors, or Jekyll will use the default settings.

<pre>
safe:        false
auto:        false
server:      false
server_port: 4000
baseurl:    /

source:      .
destination: ./_site
plugins:     ./_plugins

future:      true
lsi:         false
pygments:    false
markdown:    maruku
permalink:   date

maruku:
  use_tex:    false
  use_divs:   false
  png_engine: blahtex
  png_dir:    images/latex
  png_url:    /images/latex

rdiscount:
  extensions: []

kramdown:
  auto_ids: true,
  footnote_nr: 1
  entity_output: as_char
  toc_levels: 1..6
  use_coderay: false
  
  coderay:
    coderay_wrap: div
    coderay_line_numbers: inline
    coderay_line_numbers_start: 1
    coderay_tab_width: 4
    coderay_bold_every: 10
    coderay_css: style

</pre>