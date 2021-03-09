<table>
  <tr>
    <th>Description</th>
    <th>Method</th>
    <th>URI</th>
    <th>Headers</th>
    <th>Body</th>
    <th>Query</th>
  </tr>
  <tr>
    <td>이미지 합성</td>
    <td>POST</td>
    <td>/api/mix/:origin_post_id/:sub_post_id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>합성 이미지 게시글 생성</td>
    <td>POST</td>
    <td>/api/mix/post</td>
    <td>x-access-token</td>
    <td>
    origin_post_id <br />
    sub_post_id <br />
    is_public <br />
    image_id <br />
    </td>
    <td></td>
  </tr>
  <tr>
     <td>컨텐츠 게시글 정보 조회</td>
    <td>GET</td>
    <td>/api/mix/origin/:id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
    <tr>
     <td>컨텐츠 게시글 정보 조회</td>
    <td>GET</td>
    <td>/api/mix/sub/:id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
     <td>합성 게시글 삭제</td>
    <td>DELETE</td>
    <td>/api/mix/:id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  
</table>
