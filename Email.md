All of the standard `mailto:` tricks/links should work here as well.

## Example

```plain
# Address
mailto:someone@yoursite.com

# Address, subject
mailto:someone@yoursite.com?subject=Mail%20from%20Our%20Site

# Address, CC, BCC, subject
mailto:someone@yoursite.com?cc=someoneelse@theirsite.com,another@thatsite.com,me@mysite.com&bcc=lastperson@theirsite.com&subject=Big%20News

# Address, CC, BCC, subject, body
mailto:someone@yoursite.com?cc=someoneelse@theirsite.com,another@thatsite.com,me@mysite.com&bcc=lastperson@theirsite.com&subject=Big%20News&body=Body%20goes%20here.
```

iOS also appears to support the NTT Domoco _MATMSG specification_.

```
MATMSG:TO:someone@yoursite.com;SUB:Big News;BODY:Body goes here;;
```

## See also…

* [CSS-Tricks: Mailto Links](https://css-tricks.com/snippets/html/mailto-links/)
* [Apple URL Scheme Reference: Mail Links](https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/MailLinks/MailLinks.html#//apple_ref/doc/uid/TP40007899-CH4-SW1)
* [RFC 6068](https://tools.ietf.org/html/rfc6068)
* [MATMSG specification](https://web.archive.org/web/20130330190304/http://www.nttdocomo.co.jp:80/english/service/developer/make/content/barcode/function/application/mail/)

----

## `mailto:`
![](https://qr.ryanparman.com/qr.png?size=300&body=mailto%3Asomeone%40yoursite.com%3Fcc%3Dsomeoneelse%40theirsite.com%2Canother%40thatsite.com%2Cme%40mysite.com%26bcc%3Dlastperson%40theirsite.com%26subject%3DBig%2520News%26body%3DBody%2520goes%2520here.)

## MATMSG

![](https://qr.ryanparman.com/qr.png?size=300&body=MATMSG%3ATO%3Asomeone%40yoursite.com%3BSUB%3ABig+News%3BBODY%3ABody+goes+here%3B%3B)
