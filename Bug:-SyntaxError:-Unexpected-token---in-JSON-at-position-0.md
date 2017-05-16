# Problem

When you enter your API token and attempt to verify/validate it, you get a prompt that says something like:

    SyntaxError: Unexpected token < in JSON at position 0

![](https://cloud.githubusercontent.com/assets/4515694/26087741/1da2c8ca-3a25-11e7-9fd1-03b727d36d29.png)

# Reason 

Something is wrong with the Pinboard service. Instead of validating your API token and returning valid JSON for the extension to consume, it's returning an error page. (The extension tries to parse _that_ and fails.)

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
        "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
	<link rel="stylesheet" href="/stylesheets/main.css?v=a33a" />
	<meta http-equiv="content-type" content="text/html; charset=utf-8" />
	<title>Pinboard is Down</title>

</head>
<body id="pinboard">

<div id="banner">
  <div id="logo">
  <img src="/bluepin.gif" style="margin-right:2px;"/>
  <a style="font-size:18px" href="/">Pinboard</a>
  
  
   <div id="timer"></div>
  </div>

  <div id="top_menu">
 ...
  </div>
    <div style="clear:both"></div>

</div>
<div style="height:700px;">
<h1>Pinboard is Down</h1>


<br/>

<img src="/images/ali_knockout.jpg" />
<br/>
<p>But it cannot be kept down.
<p>Please check <a href="http://twitter.com/Pinboard/">the site Twitter account (@Pinboard)</a> and <a href="http://status.pinboard.in/">status page</a> for the latest status updates.</p>

<br/>
<div style="clear:both"></div>
</div>

<div id="footer">
&copy; Nine Fives Software.  Problems or questions?  Contact &lt;<b>support@pinboard.in</b>&gt;.
<br/>
</div>


  <div style="clear:both"></div>
  </div>
</body>

</html>
```

# Solution

The last time this occurred, the http://status.pinboard.in/ site was unavailable (I've checked it before - it never seems to be available), the Pinboard Twitter site indicated no problems, and my email to support@pinboard.in went unanswered.

On the plus side, I tried it the next morning and the service was available again. :man_shrugging: