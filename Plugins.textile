The Jekyll plugin system hooks allow you to create custom generated content specific to your site. You can run custom code for your site without having to modify the Jekyll source itself. 

h2. Installing a plugin

In your site source root, make a _plugins directory. Place your plugins here. Any file ending in *.rb inside this directory will be required when Jekyll generates your site.

In general, plugins you make will fall into one of three categories:

1. *Generators*
2. *Converters*
3. *Tags*

h2. Generators

You can create a generator when you need Jekyll to create additional content based on your own rules. For example, a generator might look like this:

<pre>
module Jekyll

  class CategoryIndex < Page
    def initialize(site, base, dir, category)
      @site = site
      @base = base
      @dir = dir
      @name = 'index.html'

      self.process(@name)
      self.read_yaml(File.join(base, '_layouts'), 'category_index.html')
      self.data['category'] = category

      category_title_prefix = site.config['category_title_prefix'] || 'Category: '
      self.data['title'] = "#{category_title_prefix}#{category}"
    end
  end

  class CategoryGenerator < Generator
    safe true
    
    def generate(site)
      if site.layouts.key? 'category_index'
        dir = site.config['category_dir'] || 'categories'
        site.categories.keys.each do |category|
          write_category_index(site, File.join(dir, category), category)
        end
      end
    end
  
    def write_category_index(site, dir, category)
      index = CategoryIndex.new(site, site.source, dir, category)
      index.render(site.layouts, site.site_payload)
      index.write(site.dest)
      site.pages << index
    end
  end

end
</pre>

In this example, our generator will create a series of files under the `categories` directory for each category, listing the posts in each category using the `category_index.html` layout.

Generators are only required to implement one method:

1. *generate*: string output of the content being generated

h2. Converters

If you have a new markup language you'd like to include in your site, you can include it by implementing your own converter. Both the markdown and textile markup languages are implemented using this method. *Please note that Jekyll will only convert files that also have a YAML header at the top*. If there is no YAML header at the top of the file, Jekyll will ignore it and not send it through the converter.

Below is a converter that will take all posts ending in .upcase and process them using the UpcaseConverter:

<pre>
module Jekyll
  class UpcaseConverter < Converter
    safe true

    priority :low

    def matches(ext)
      ext =~ /upcase/i
    end 

    def output_ext(ext)
      ".html"
    end

    def convert(content)
      content.upcase
    end
  end
end
</pre>

Converters should implement at a minimum 3 methods:

1. *matches*: Called to determine whether the specific converter will run on the page.
2. *output_ext*: The extension of the outputted file, usually ".html"
3. *convert*: Logic to do the content conversion

In our example, UpcaseConverter#matches checks if our filename ends in the word 'upcase', and will render using the converter if it does. It will call UpcaseConverter#convert to process the content - in our simple converter we're simply capitalizing the entire content string. Finally, when it saves the page, it will do so with the .html extension.

h2. Tags

If you'd like to include custom liquid tags in your site, you can do so by hooking into the tagging system. Built-in examples from jekyll include the 'highlight' and the 'include' tag.

As an example, here is a custom liquid tag that will output the time the page was rendered:

<pre>
module Jekyll
  class RenderTimeTag < Liquid::Tag

    def initialize(tag_name, text, tokens)
      super
      @text = text
    end

    def render(context)
      "#{@text} #{Time.now}"
    end
  end
end

Liquid::Template.register_tag('render_time', Jekyll::RenderTimeTag)
</pre>

At a minimum, liquid tags must implement:

1. *render*: Outputs the content of the tag

You must also register the custom liquid tag with the Liquid templating system by calling:

<code>Liquid::Template.register_tag('render_time', Jekyll::RenderTimeTag)</code>

In the example above, we can place the following tag anywhere in one of our pages:

<pre>{% render_time page rendered at: %}</pre>

And we would get something like this on the page:

<pre>page rendered at: Tue June 22 23:38:47 -0500 2010</pre>

h2. Liquid filters

You can add your own filters to the liquid system much like you can add tags above. Filters are simply modules that export their methods to liquid. All methods will have to take at least one parameter which represents the input of the filter. The return value will be the output of the filter. 

<pre>
module Jekyll
  module AssetFilter
    def asset_url(input)      
      "http://www.example.com/#{input}?#{Time.now.to_i}"
    end
  end
end

Liquid::Template.register_filter(Jekyll::AssetFilter)
</pre>

*Advanced:* you can access the <code>site</code> object through the <code>@context.registers</code> feature of liquid. Registers a hash where arbitrary context objects can be attached to. In Jekyll you can access the site object through registers. As an example, you can access the global configuration (_config.yml) like this: <notextile><code>@context.registers[:site].config['cdn']</code></notextile>. 

h3. Flags

There are two flags to be aware of when writing a plugin:

1. *safe*: boolean that allows a plugin to be safely included in jekyll core for exclusion from use with GitHub pages. In general, set this to true.
2. *priority*: determines what order the plugin is loaded in. Valid values are: :lowest, :low, :normal, :high, :highest

<a id="available-plugins"></a>

h2. Available Plugins

There are a few useful, prebuilt plugins at the following locations:

# "Truncate HTML while preserving markup structure":https://github.com/MattHall/truncatehtml by "Matt Hall":http://codebeef.com
# "Generic Blog Plugins by Jose Diaz-Gonzalez":https://github.com/josegonzalez/josediazgonzalez.com/tree/master/_plugins : Contains plugins for tags, categories, archives, as well as a few liquid extensions
# "Domain Name Filter by Lawrence Woodman":https://github.com/LawrenceWoodman/domain_name-liquid_filter : Filters the input text so that just the domain name is left
# "Jekyll Plugins by Recursive Design":http://recursive-design.com/projects/jekyll-plugins/ : Plugin to generate Project pages from github readmes, a Category page plugin, and a Sitemap generator
# "Tag Cloud Plugin from a Jekyll walk-through":http://vitobotta.com/how-to-migrate-from-wordpress-to-jekyll/ : Plugin to generate a Tag Cloud
# "Pygments Cache Path by Raimonds Simanovskis":https://github.com/rsim/blog.rayapps.com/blob/master/_plugins/pygments_cache_patch.rb : Plugin to cache syntax-highlighted code from Pygments
# "Delicious Plugin by Christian Hellsten":https://github.com/christianhellsten/jekyll-plugins : Fetches and renders bookmarks from delicious.com.
# "Ultraviolet plugin by Steve Alex":https://gist.github.com/480380 : Jekyll Plugin for Ultraviolet
# "HAML plugin by Sam Z":https://gist.github.com/517556 : HAML plugin for jekyll
# "ArchiveGenerator by Ilkka Laukkanen":https://gist.github.com/707909 : Uses "this archive page":https://gist.github.com/707020 to generate archives
# "Tag Cloud Plugin by Ilkka Laukkanen":https://gist.github.com/710577 : Jekyll tag cloud / tag pages plugin
# "HAML/SASS Converter by Adam Pearson":https://gist.github.com/481456 : Simple haml-sass conversion for jekyll. "Fork":https://gist.github.com/528642 by Sam X
# "SASS scss Converter by Mark Wolfe":https://gist.github.com/960150 : Jekyll Converter which uses the new css compatible syntax, based on the one written by Sam X. 
# "GIT Tag by Alexandre Girard":https://gist.github.com/730347 : Jekyll plugin to add Git activity inside a list
# "Draft/Publish Plugin by Michael Ivey":https://gist.github.com/49630
# "Less.js generator by Andy Fowler":https://gist.github.com/642739 : Jekyll plugin to render less.js files during generation.
# "Less Converter by Jason Graham":https://gist.github.com/639920 : A Jekyll plugin to convert a .less file to .css
# "Less Converter by Josh Brown":https://gist.github.com/760265
# "Less Converter by Aggelos Orfanakos":https://gist.github.com/875693 : Jekyll plugin for converting less files with node.js and less.js
# "MathJax Liquid Tags by Jessy Cowan-Sharp":https://gist.github.com/834610 : A simple liquid tag for Jekyll that converts {% m %} and {% em %} into inline math, and {% math %} and {% endmath %} into block equations, by replacing with the appropriate MathJax script tags.
# "Non-JS Gist Tag by Brandon Tilley":https://gist.github.com/1027674 A Liquid tag for Jekyll sites that allows embedding Gists and showing code for non-JavaScript enabled browsers and readers.
# "Growl Notification Generator by Tate Johnson":https://gist.github.com/490101
# "Growl Notification Hook by Tate Johnson":https://gist.github.com/525267 : Better alternative to the above, but requires his "hook" fork.
# "Version Reporter by Blake Smith":https://gist.github.com/449491
# "Upcase Converter by Blake Smith":https://gist.github.com/449463
# "Render Time Tag by Blake Smith":https://gist.github.com/449509
# "Summarize Filter by Mathieu Arnold":https://gist.github.com/731597
# "Status.net/OStatus Tag by phaer":https://gist.github.com/912466
# "CoffeeScript converter by phaer":https://gist.github.com/959938 : Put this file in _plugins/ and write a YAML header to your .coffee files (i.e. "---\n---\n"). See http://coffeescript.org for more info
# "Raw Tag by phaer.":https://gist.github.com/1020852 : Keeps liquid from parsing text betweeen {% raw %} and {% endraw %}
# "URL encoding by James An":https://gist.github.com/919275
# "Sitemap.xml Generator by Michael Levin":http://www.kinnetica.com/projects/jekyll-sitemap-generator/
# "Markdown references by Olov Lassus":https://gist.github.com/961336 : Keep all your markdown reference-style link definitions in one file (_references.md)
# "Full-text search by Pascal Widdershoven":https://github.com/PascalW/jekyll_indextank : Add full-text search to your Jekyll site with this plugin and a bit of JavaScript.
# "Stylus Converter":https://gist.github.com/988201 Convert .styl to .css.
# "Embed.ly client by Robert Böhnke":https://github.com/robb/jekyll-embedly-client Autogenerate embeds from URLs using oEmbed.
# "Tag Cloud":http://yeban.in/jekyll-tag-cloud.html ("Source":https://github.com/yeban/weblog/blob/master/_plugins/tag_cloud.rb) : Flexible. Logarithmic distribution. Usage eg: {% tag_cloud font-size: 50 - 150%, threshold: 2 %}.
# "Related Posts by Lawrence Woodman":https://github.com/LawrenceWoodman/related_posts-jekyll_plugin : Overrides @site.related_posts@ to use categories to assess relationship
# "AliasGenerator by Thomas Mango":https://github.com/tsmango/jekyll_alias_generator : Generates redirect pages for posts when an alias configuration is specified in the YAML Front Matter.
# "FlickrSetTag by Thomas Mango":https://github.com/tsmango/jekyll_flickr_set_tag : Generates image galleries from Flickr sets.
# "Projectlist by Frederic Hemberger":https://github.com/fhemberger/jekyll-projectlist : Loads all files from a directory and renders the entries into a single page, instead of creating separate posts.
# "Tiered Archives by Eli Naeher":https://gist.github.com/88cda643aa7e3b0ca1e5 : creates a tiered template variable that allows you to create archives grouped by year and month.
# "Jammit generator by Vladimir Andrijevik":https://gist.github.com/1224971 : enables use of "Jammit":http://documentcloud.github.com/jammit/ for JavaScript and CSS packaging.
# "oEmbed Tag by Tammo van Lessen":https://gist.github.com/1455726 : enables easy content embedding (e.g. from YouTube, Flickr, Slideshare) via oEmbed.
# "Company website and blog plugins":https://github.com/flatterline/jekyll-plugins by Flatterline, a "Ruby on Rails development company":http://flatterline.com/ : portfolio/project page generator, team/individual page generator, author bio liquid template tag for use on posts and a few other smaller plugins.
# "Transform Layouts":https://gist.github.com/1472645 Monkey patching allowing HAML layouts (you need a HAML Converter plugin for this to work)