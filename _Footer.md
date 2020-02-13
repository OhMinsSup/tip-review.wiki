[@stomp/stompjs => API문서](https://stomp-js.github.io/api-docs/latest/index.html)

```javascript  
 voteRanking = (id: number, currentPercent: number) => {
     const { artistList, totalCount } = this.state;
     const filterItem = artistList.filter(artist => {
       return currentPercent === (artist.count / totalCount) * 100 && artist.id !== id;
     });

     filterItem.map(item => {
       $(`.ranking-${item.id}`).text(item.ranking);
     });
   };
```