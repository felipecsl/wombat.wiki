# Callbacks

Unfortunately, real world web pages are not clean and lean asking to be crawled by a 6 year old kid. What we see instead is that we usually have to clean up and/or transform the data we retrieve before using it. This is where callbacks come for the rescue. Callbacks are specified using a block, similar to Nested properties. The key difference is that callbacks take the selector parameter as well, whereas nested properties take no arguments other than the block itself. Let's see the example below, again with our GitHub crawler:

```ruby
class GithubCrawler
  include Wombat::Crawler
  base_url "http://www.github.com"
  list_page "/"

  explore "xpath=//ul/li[2]/a" do |e|
    e.gsub(/Explore/, "LOVE")
  end
end

puts GithubCrawler.new.crawl
# outputs => 

{
  "explore"=>"LOVE GitHub"
}
```

See the difference? The explore property takes the selector argument **and** a block. The block will be called once the property has been extracted from the page, with the exact text we got from there. Then, once inside the block, it is your chance to clean it up, transform, modify, whatever. The returned value from that block will be the final value for that property. In this case, the Github page gives us the string ``Explore GitHub`` for that selector, then we replace the word ``Explore`` with the word ``LOVE``, and get "LOVE GitHub".
