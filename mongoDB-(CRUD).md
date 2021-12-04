## Comment
* commentSchema
```
const commentSchema = mongoose.Schema({
  writer: {
    type: String,
  },
  content: {
    type: String,
  },
  created_date: {
    type: String,
  },
  postNO: {
    type: Number,
  },

});
```
| data | 설명 |
| -- | -- |
| writer | 작성자명 |
| content | 작성 내용 |
| created_date | 작성일 |
| postNO | 글 번호 |

