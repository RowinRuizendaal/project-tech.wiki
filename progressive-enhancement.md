# Progressive enhancement

**Desk research**

Progressive enhancement is a principle in web development that ensures that websites and web applications using modern technologies will still work in browsers that do not support these functions.

In progressive enhancement, a website or web application first develops a basic version that works entirely for visitors with outdated browsers, functional limitations, surfing while they have disabled certain techniques such as JavaScript, deviating devices and screen resolutions, or with a slow connection. Additional functionality that enriches the user experience and the operation of the user interface is added as a layer on top of the basic version.

Users with mobile devices such as smartphones can encounter limitations when using 'normal' websites. Think of smaller screens, slower internet connections, and the absence of a mouse pointer. Not long ago, mobile visitors and users on the web invariably had to settle for a greatly reduced user experience, unless a separate mobile version of a visited website was offered.

By applying progressive enhancement in the development of a website when designing and writing the source code and layout code, one product can be created that offers an equal experience for all visitors. Partly by applying the principles of responsive web design, the same product can respond to the advantages and limitations of different hardware, software, and connections.


**Elements by tag name exercises**
```
  function byTagName(node, tagName) {
    // Your code here
	  let tagname = node.querySelectorAll(tagName);
    return tagname
  }


  console.log(byTagName(document.body, "h1").length);
  // → 1
  console.log(byTagName(document.body, "span").length);
  // → 3
  let para = document.querySelector("p");
  console.log(byTagName(para, "span").length);
  // → 2

  ```


**Read**

**Chapter 13: JavaScript And The Browser**

For example, the Hypertext Transfer Protocol (HTTP) is a protocol for retrieving named resources (chunks of information, such as web pages or pictures). It specifies that the side making the request should start with a line like this, naming the resource and the version of the protocol that it is trying to use:

GET /index.html HTTP/1.1

The Transmission Control Protocol (TCP) is a protocol that addresses this problem. All Internet-connected devices “speak” it, and most communication on the Internet is built on top of it.

A TCP connection works as follows: one computer must be waiting, or listening, for other computers to start talking to it. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. For example, when we want to send an email using the SMTP protocol, the machine through which we send it is expected to be listening on port 25.

```
  http://eloquentjavascript.net/13_browser.html
 |      |                      |               |
 protocol       server               path
```

 It was fun to read this chapter since a lot of things are recognizable from my IT study.


**Chapter 14: The Document Object Model**

The global binding document gives us access to these objects. Its documentElement property refers to the object representing the <html> tag. Since every HTML document has a head and a body, it also has head and body properties, pointing at those elements.

We call a data structure a tree when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined root. In the case of the DOM, document.documentElement serves as the root.

As an example of this poor integration, consider the childNodes property that element nodes in the DOM have. This property holds an array-like object, with a length property and properties labeled by numbers to access the child nodes. But it is an instance of the NodeList type, not a real array, so it does not have methods such as slice and map.

When dealing with a nested data structure like this one, recursive functions are often useful. The following function scans a document for text nodes containing a given string and returns true when it has found one:

```
function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let i = 0; i < node.childNodes.length; i++) {
      if (talksAbout(node.childNodes[i], string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}

console.log(talksAbout(document.body, "book"));
// → true
```

Because childNodes is not a real array, we cannot loop over it with for/of and have to run over the index range using a regular for loop or use Array.from.
The nodeValue property of a text node holds the string of text that it represents.

```
<p>The <img src="img/cat.png" alt="Cat"> in the
  <img src="img/hat.png" alt="Hat">.</p>

<p><button onclick="replaceImages()">Replace</button></p>

<script>
  function replaceImages() {
    let images = document.body.getElementsByTagName("img");
    for (let i = images.length - 1; i >= 0; i--) {
      let image = images[i];
      if (image.alt) {
        let text = document.createTextNode(image.alt);
        image.parentNode.replaceChild(text, image);
      }
    }
  }
</script>
```

The main reason I introduced selector syntax—the notation used in style sheets to determine which elements a set of styles apply to—is that we can use this same mini-language as an effective way to find DOM elements.

The querySelectorAll method, which is defined both on the document object and on element nodes, takes a selector string and returns a NodeList containing all the elements that it matches.

Unlike methods such as getElementsByTagName, the object returned by querySelectorAll is not live. It won’t change when you change the document. It is still not a real array, though, so you still need to call Array.from if you want to treat it like one.

The querySelector method (without the All part) works in a similar way. This one is useful if you want a specific, single element. It will return only the first matching element or null when no element matches.


**My progressive enhancement**

In the following image, you will see how I am going to use progressive enhancement,
In the first section, you will see my dating app feature containing only HTML, after that, you will see my dating app feature with HTML & CSS and as
final you will see my dating app feature with HTML, CSS & javascript

![group1](https://rowinruizendaal.github.io/project-tech/img/progressive-enhancement/all-in-1.jpg)

Wireflow:
![wireflow](https://rowinruizendaal.github.io/project-tech/img/progressive-enhancement/Wireflow.png)

Happy flow:
![happyflow](https://rowinruizendaal.github.io/project-tech/img/progressive-enhancement/happy-flow.png)

Error state:
![Error state](https://rowinruizendaal.github.io/project-tech/img/progressive-enhancement/error state.png)










**sources**

Berners-Lee, T. (z.d.). JavaScript and the Browser :: Eloquent JavaScript. Retrieved on 11 may 2020, from https://eloquentjavascript.net/13_browser.html

Marketingtermen. (z.d.). Wat is progressive enhancement? Retrieved on 11 may 2020, from
https://www.marketingtermen.nl/begrip/progressive-enhancement

Nietzsche, F. (z.d.). The Document Object Model :: Eloquent JavaScript. Retrieved on 11 may 2020, from https://eloquentjavascript.net/14_dom.html#c_mDHDYNTxd7