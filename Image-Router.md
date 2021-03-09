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
    <td>이미지 조회</td>
    <td>GET</td>
    <td>/api/images/:id</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>게시글 이미지 업로드</td>
    <td>POST</td>
    <td>/api/images/posts</td>
    <td>x-access-token</td>
    <td>file(.jpeg ...)</td>
    <td></td>
  </tr>
  <tr>
     <td>프로필 이미지 업로드</td>
    <td>POST</td>
    <td>/api/images/prifiles</td>
    <td>x-access-token</td>
    <td>file(.jpeg ...)</td>
    <td></td>
  </tr>
    <tr>
     <td>이미지 삭제</td>
    <td>DELETE</td>
    <td>/api/images/:id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  
</table>
