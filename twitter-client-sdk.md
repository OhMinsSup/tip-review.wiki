// twitter libraries

https://developer.twitter.com/en/docs/developer-utilities/twitter-libraries
https://github.com/ciaranj/node-oauth

```javascript
    (function(d, s, id) {
      let js,
        // eslint-disable-next-line prefer-const
        fjs = d.getElementsByTagName(s)[0],
        // eslint-disable-next-line prefer-const
        t = (window as any).twttr || {};
      if (d.getElementById(id)) return t;
      // eslint-disable-next-line prefer-const
      js = d.createElement(s);
      js.id = id;
      js.src = 'https://platform.twitter.com/widgets.js';
      // eslint-disable-next-line @typescript-eslint/no-non-null-assertion
      fjs.parentNode!.insertBefore(js, fjs);

      t._e = [];
      t.ready = function(f) {
        t._e.push(f);
      };

      return t;
    })(document, 'script', 'twitter-wjs');
```