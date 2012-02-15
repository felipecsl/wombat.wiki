# Nesting

You can nest properties that look better together:

```ruby
class GithubCrawler
  include Wombat::Crawler
  base_url "http://www.github.com"
  list_page "/"

  headline "xpath=//h1"

  benefits do |b|
    b.team_mgmt "css=.column.leftmost h3"
    b.code_review "css=.column.leftmid h3"
    b.hosting "css=.column.rightmid h3"
    b.collaboration "css=.column.rightmost h3"
  end
end

puts GithubCrawler.new.crawl
# outputs => 

{
  "headline"=>"1,338,564 people hosting over 4,066,093 git repositories", 
  "benefits"=>{
    "team_mgmt"=>"Team management", 
    "code_review"=>"Code review", 
    "hosting"=>"Reliable code hosting", 
    "collaboration"=>"Open source collaboration"
  }
}
```

In the ``GithubCrawler`` we grouped together all the selectors for benefits information using a block. The block should receive a parameter that can be used to specify all the properties in that group, through ``b.team_mgmt`` and ``b.code_review``, for example. The same rules from top level properties apply here.

You can even nest several levels deep!

```ruby
class GithubCrawler
  include Wombat::Crawler
  base_url "http://www.github.com"
  list_page "/"

  benefits do |b|
    b.team_mgmt "css=.column.leftmost h3"
    b.links do |l|
      l.team_mgmt "xpath=//div[@class='column leftmost']//a/@href"
    end
  end
end

puts GithubCrawler.new.crawl
# outputs => 

{
  "benefits"=>{
    "team_mgmt"=>"Team management", 
    "links"=>{
      "team_mgmt"=>"/features/projects/collaboration"
    }
  }
}
```
