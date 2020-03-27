```javascript
        const textBuffer = await fetch(this.leaveTerms[0].fileUrl).then(res => res.body);
        if (textBuffer) {
           const reader = textBuffer.getReader();
           const readData = await reader.read();
           if (readData) {
             const text = new TextDecoder("EUC-KR").decode(readData.value);
             console.log(text);
           }
        }
```