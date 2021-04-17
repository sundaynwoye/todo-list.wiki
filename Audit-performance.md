The following Web Performance Audit was done using Chrome’s Developer Tools. 
## Competitor site
http://todolistme.net/

![](https://user-images.githubusercontent.com/41244655/115097436-23027480-9f22-11eb-9e0d-49ee5f1c4d33.PNG)

![](https://user-images.githubusercontent.com/41244655/115098624-ef771880-9f28-11eb-8d48-ac2f46bac2cf.PNG)

* First Contentful Paint<br>
First Contentful Paint marks the time at which the first text or image is painted.

* Speed Index<br>
Speed Index shows how quickly the contents of a page are visibly populated.

* Largest Contentful Paint<br>
Largest Contentful Paint marks the time at which the largest text or image is painted.

* Time to Interactive<br>
Time to interactive is the amount of time it takes for the page to become fully interactive.

* Total Blocking Time<br>
Sum of all time periods between FCP and Time to Interactive, when task length exceeded 50ms, expressed in milliseconds.

* Cumulative Layout Shift<br>
Cumulative Layout Shift measures the movement of visible elements within the viewport.

![](https://user-images.githubusercontent.com/41244655/115099908-f4d86100-9f30-11eb-92cd-c6ec2b2df200.PNG)

For users on slow connections, external scripts (Google Ads) dynamically injected via `document.write()` can delay page load by tens of seconds.
## Todo-list app
![](https://user-images.githubusercontent.com/41244655/115110191-13ab1780-9f72-11eb-8537-9ed19dadb59e.PNG)

![](https://user-images.githubusercontent.com/41244655/115110278-78ff0880-9f72-11eb-925e-c2c57632b507.PNG)

![](https://user-images.githubusercontent.com/41244655/115110538-d778b680-9f73-11eb-9f58-f32b09edf7f1.PNG)

* HTTP/2 offers many benefits over HTTP/1.1, including binary headers and multiplexing.
* Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.
* Consider reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load.
## Conclusion
App todo-list-app performs very efficient comparing to competitor. There is a space for further developments with regards of keeping app small and quick. It would be optimal to use dedicated CSS and continuing using vanilla JavaScript.