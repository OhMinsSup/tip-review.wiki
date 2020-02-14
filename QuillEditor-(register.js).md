
```javascript
import Quill from 'quill';

const BlockEmbed = Quill.import('blots/block/embed');
const icons = Quill.import('ui/icons');
icons.tweet = '<i class="mdi mdi-twitter" style="height: 24px;line-height: 3px;width: 28px;"></i>';
icons.youtube =
  '<i class="mdi mdi-youtube" style="height: 24px;line-height: 3px;width: 28px;"></i>';

class YoutubeBlot extends BlockEmbed {
  static create(url) {
    const node = super.create();
    node.setAttribute('src', url);
    node.setAttribute('frameborder', '0');
    node.setAttribute('allowfullscreen', true);
    return node;
  }

  static formats(node) {
    // eslint-disable-next-line prefer-const
    let format = {};
    if (node.hasAttribute('height')) {
      format.height = node.getAttribute('height');
    }
    if (node.hasAttribute('width')) {
      format.width = node.getAttribute('width');
    }
    return format;
  }

  static value(node) {
    return node.getAttribute('src');
  }

  format(name, value) {
    if (name === 'height' || name === 'width') {
      if (value) {
        this.domNode.setAttribute(name, value);
      } else {
        this.domNode.removeAttribute(name, value);
      }
    } else {
      super.format(name, value);
    }
  }
}

YoutubeBlot.blotName = 'youtube';
YoutubeBlot.tagName = 'iframe';

class TweetBlot extends BlockEmbed {
  static create(id) {
    const node = super.create();
    node.dataset.id = id;
    twttr.widgets.createTweet(id, node);
    return node;
  }

  static value(domNode) {
    return domNode.dataset.id;
  }
}

TweetBlot.blotName = 'tweet';
TweetBlot.tagName = 'div';
TweetBlot.className = 'tweet';

Quill.register(TweetBlot);
Quill.register(YoutubeBlot);
```