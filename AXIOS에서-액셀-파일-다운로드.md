```javascript
//GET
downCsList(){                
    axios({
        method: 'GET',
        url: 'http://localhost:9099/list/testDownload',                 
        responseType: 'blob' // 가장 중요함
    })    
    .then(response =>{        
        const url = window.URL.createObjectURL(new Blob([response.data], { type: response.headers['content-type'] }));
        const link = document.createElement('a');
        link.href = url;
        link.setAttribute('download', 'test.xlsx');
        document.body.appendChild(link);
        link.click();
    })                                
}
```

```javascript
//POST
axios({
    method: 'POST',
    url: 'http://localhost:9099/list/download',
    responseType: 'blob',
    headers: {
        "Content-Type": "application/json"
    },   
    data: {
        custCode: custCodeVal,
        startTime: startTimeVal,
        endTime: endTimeVal       
    } 
})
.then(response =>{
    const url = window.URL.createObjectURL(new Blob([response.data], { type: response.headers['content-type'] }));
    const link = document.createElement('a');
    link.href = url;
    link.setAttribute('download', 'test.xlsx');
    document.body.appendChild(link);
    link.click();
})
```