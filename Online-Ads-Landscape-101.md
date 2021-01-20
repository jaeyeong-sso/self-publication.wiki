# AdTech Terminologies & Stakeholders

## The Stakeholders

In this post, I’m going to cover the domain knowleges on the online advertising echsystem at a basic level. I’m being careful to say but I’m aware of what “online” term means the comprehensive concept regarding the “programatics” and “digital” terms nowdays. ecspecialy, there is a key definition about the “programatics” term.

`"Programmatic advertising is the automated buying and selling of online advertising."`

BTW, let’s get strated with understanding who is involved in this ‘playground’.

The crucial stakeholders are a publisher and adversiter.
In the early days, there used to be a trade between them directly – an advertiser buys the some area(a.k.a “Ad Slot”) from a publisher who owns the advertisement media, directly. 
It was probably quite tough to make transaction promptly.

Thus, another stakeholder appeared to juggle this case – the Advertising Agency(professional online maketer run campaigns on the behalf of advertiser), at which point the situation has become as follows.


(A number of publisher could be considered in combination upon the advertiser’s flavor.)


![stakeholder-introduction](https://user-images.githubusercontent.com/10162969/105156321-0509bb80-5b4f-11eb-8743-4d512aafb347.jpg)

But, how to achive an above sophisticated scenario in a technical standpoint ?
(“Programmatic Advertising” comes in.)



As I cited before, “Programatics Advertising” term is known as a methodology to automate a advertising trade. thus, I’m going to say the concrete solution how dose it work well.
It is “RTB(Real-Time Bidding)” – refers to the purchase of advertising through real-time auction.
As you can imagine, the bidding is a most ideal way to maximize profits of not only publisher but also advertiser.

I found a useful information to broaden our’s horizons.

On the link below, Google illustrates very well how the online ads echosystem is made up of.

_[Google Developers : Third Party Vendor and Technology Definitions](https://developers.google.com/third-party-ads)_

I strongly recommand to review the description of the each terms.
But I think it is worth to mention on specific items especially in this article.


The first one is the term of “Ad Server”.

Even though there was no mention of ‘~for Publisher’, I think we need to understand what is difference between publisher and advertiser from an ad server role point of view.
According to the below article, we can figure out how a couple of ad servers are collaborated.

_[What is an Ad-Server ?](https://clearcode.cc/blog/what-is-an-ad-server)_

Before we get into the ad serving flow, I want to put together preconditions as follow.

- Basically, the ads which appear on pages(i.e. website) are constantly changing.
- Publisher owns the web server(to server web content) and ad server(to server ad by itself).
  : Pusblisher’s ad server is known as the First-party ad server.
- A number of the Advertiser’s ad servers (a.k.a Third-party ad server) participate in serving ads.


Publisher’s Ad Server acts as :
The publsher’s ad servers manages ad slots on their websites and displays ads that have been sold directly to advertisers via direct campaigns. the primary function of this ad servers is to serve thiers own ads. but when no direct campaigns are available, the ad server will server ads from SSP and Ad-Network.

Advertiser’s Ad Server  acts as :
This type of  ad server aggregates ad campaign data across the multiple publishers and then it manages and tracks these advertising campaigns over the publisher’s area. ultimately, it collects data and verifies on specific metrics, sush as impressions and clicks.

<img width="916" alt="comm-ad-servers" src="https://user-images.githubusercontent.com/10162969/105156802-a85ad080-5b4f-11eb-90d1-95be48484981.png">

Publisher’s Ad Server – How to work.

Step. #1 : An user visits the publisher’s website and user’s browser receive the web contents which contains ad tag from the publisher’s web server.

_[What are Ad Tags ?](https://headerbidding.co/ad-tag/) - "It is not just a static markup but the chunks of code snippet which could be excutabled"_