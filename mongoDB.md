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

## CurrentPosts
* currentPostSchema
```
const currentPostSchema = mongoose.Schema({
  num_of_total_posts: {
    type: Number,
  },
  current_top_post_num: {
    type: Number,
  },
});
```
| data | 설명 |
| -- | -- |
| num_of_total_posts | 총 작성글 개수 |
| current_top_post_num | 가장 높은 글 번호 |


## Post
* postSchema
```
const postSchema = mongoose.Schema({
  postNO: {
    type: Number,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  no_comments: {
    type: Number,
  },
  likes: {
    type: Number,
  },
  userID: {
    type: String,
    maxlength: 50,
    required: true,
  },
  created_date: {
    type: String,
  },
  views: {
    type: Number,
  },
  content: {
    type: String,
  },
  likeUsers: {
    type: [String],
  },
});
```
| data | 설명 |
| -- | -- |
| postNO | 글 번호 |
| title | 제목 |
| no_comments | 댓글 개수 |
| userID | 작성자 ID |
| created_date | 작성일 |
| content | 본문 |
| likeUsers | 좋아요한 유저 |


## User
* userSchema
```
const userSchema = mongoose.Schema({
  userID: {
    type: String,
    maxlength: 15,
    required: true,
  },
  password: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  age: {
    type: String,
    required: true,
  },
  phoneNum: {
    type: String,
    required: true,
  },
});
```
| data | 설명 |
| -- | -- |
| userID | 유저 아이디 |
| password | 유저 비밀번호 |
| email | 이메일 |
| age | 나이 |
| phoneNum | 휴대폰 번호 |


