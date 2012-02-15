# Iterators

If you need to iterate over a list of nodes that match the same selector, you can use the ``for_each`` construct. It takes a selector and a block and yields as many times as the number of elements that were found in that page for that selector. Basically this construct narrows down the context to the elements returned by the selector given to ``for_each`` and crawls each one of the elements found in the page. This one is a bit complicated, we better give a good example:

```ruby
class GithubCrawler
  include Wombat::Crawler
  base_url "http://www.github.com"
  list_page "/explore"

  for_each "css=ol.ranked-repositories li" do
    repo 'css=h3'
    description 'css=p.description'
  end
end

puts GithubCrawler.new.crawl
# outputs => 

{
  "repo"=>["jairajs89 / Touchy.js", "mcavage / node-restify", "notlion / streetview-stereographic", "twitter / bootstrap", "stolksdorf / Parallaxjs"], 
  "description"=>["A simple light-weight JavaScript library for dealing with touch events", "node.js REST framework specifically meant for web service APIs", "Shader Toy + Google Map + Panoramic Explorer", "HTML, CSS, and JS toolkit from Twitter", "a Library for Javascript that allows easy page parallaxing"]
}
```

Remember that, by default, properties will return only the first element that matches the given selector. So, for the example above, even if there are several ``h3`` elements inside each ``li``, only the first matching element will be returned. If you want to retrieve all the matching elements, use the option ``:list`` instead of the default ``:text`` (**not implemented yet**).

# Additional resources
 * [API Documentation](http://rubydoc.info/gems/wombat/0.2.0/frames)
 * [Nokogiri documentation](https://github.com/tenderlove/nokogiri/wiki/)