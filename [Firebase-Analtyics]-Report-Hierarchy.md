If you use “App+Web” property, you can choose the template betweem two things.

* “Firebase reporting”
* “Reporting Beta”

[Note]. It seems that “App+Web” property is alway used instead of “App” property under the situation – the Firebase account linked with GA.

The characteristics of ‘Firebase reporting’
: GA just shows the exactly same screen(report & chart) with Firebase Analytics Screen.

* Characteristic (1). All event could be transformed as ‘conversion signal’ at any time.
* Characteristic (2). Items “Acquisition:source” might be calculated from event name as “screen_view”.
* Characteristic (3). Items “Daily user engagement might be calculated from conversion event name as “first_open”.
* Characteristic (4). Every user environment variable(i.e. platform , location, device, demography) is managed with category name as “Audience”.
* Characteristic (5). Under the Conversion, Item ‘Network Setting’, there are postback setting which could be interlocked with porpular Ad medias (i.g. Ad Network) not in Google’s possession(i.g. Google Ads).
* Characteristic (6). The realtime point of view – ‘StreamView’, it shows the below dimension or metric during the last 30 min.
   * User/Event count per min.
   * Top Event / Location / App version
   * Random specific user’s snapshot data

<img width="932" alt="Firebase-reporting" src="https://user-images.githubusercontent.com/10162969/105158948-e527c700-5b51-11eb-8a0d-1d104346b8a0.png">


The characteristics of ‘Reporting (Beta)’
: I think this type of report might be a standard template because it looks marketer friendly.

* Characteristic (1). It is partially identical with Firebase Analytics.
   * Reatime / Event & Conversion / (Under the ‘Configure’ category) Audiences / User Properties / Debug View
* Characteristic (2).  There is additional categorization in comparison with ‘Firebase Reporting’, about “REPORTS” items.
* Characteristic (2).  Powerful feature, “Anlaysis” (Explore > Analysis) is supported (looks like some visualization tool, TABLEAU).
   * Multiple pivot-like User Experience(a holistic-view) are offered.

![Reporting-Beta](https://user-images.githubusercontent.com/10162969/105159211-29b36280-5b52-11eb-8bb2-2293f97a89b1.png)