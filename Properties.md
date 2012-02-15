# Properties

In this documentation we refer to the word _property_ several time, so let's define it: For Wombat, properties are the pieces of information that you want to extract from the parsed document. In the example above, they are **some_data** and **another_info**. You can choose your own names for them, again, just respecting the convention rules (no spaces or special characters). Properties can be of 3 types: Text, HTML or Lists.

## Text Properties

This is the default type of property if you don't specify anything. It will search the document for the provided selector and return the text of the first matching element.

## HTML properties

Sometimes you want to extract verbatim content from the page. In order to do that, you can specify additional parameters for your property. After the selector, the next parameter is the content format. The current supported options are ``:text`` (default) and ``:html``. If you specify ``:html`` format, the entire ``inner_html`` string will be returned for that selector. Again with our GithubCrawler:

```ruby
class GithubCrawler
  include Wombat::Crawler
  base_url "http://www.github.com"
  list_page "/"

  what_is "css=.column.secondary p", :html
end

puts GithubCrawler.new.crawl
# outputs => 

{
  "what_is"=>"GitHub is the best way to collaborate with others.  Fork, send pull requests and manage all your <strong>public</strong> and <strong>private</strong> git repositories."
}
```

As you can see, **&lt;strong&gt;** elements are preserved in the resulting hash, since the property is marked as ``:html``

## Lists properties (Not implemented yet)
