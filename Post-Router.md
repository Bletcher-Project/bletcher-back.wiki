<table>
  <tr>
    <th>Description</th>
    <th>Method</th>
    <th>URI</th>
    <th>Headers</th>
    <th>Body</th>
  </tr>
  <tr>
    <td>게시글 생성</td>
    <td>POST</td>
    <td>/api/posts/</td>
    <td>x-access-token</td>
    <td>
      <li>title</li>
      <li>description</li>
      <li>is_public</li>
      <li>user_id</li>
      <li>image_id</li>
      <li>category_id</li>
    </td>
  </tr>
  <tr>
    <td>게시글 수정</td>
    <td>PUT</td>
    <td>/api/posts/:id</td>
    <td>x-access-token</td>
    <td>
      <li>title</li>
      <li>description</li>
      <li>is_public</li>
      <li>category_id</li>
    </td>
  </tr>
  <tr>
    <td>게시글 삭제</td>
    <td>DELETE</td>
    <td>/api/posts/:id</td>
    <td>x-access-token</td>
    <td></td>
  </tr>
  <tr>
    <td>모든 게시글 최신순 불러오기</td>
    <td>GET</td>
    <td>/api/posts?page=1?limit=10</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>특정 게시글 불러오기</td>
    <td>GET</td>
    <td>/api/posts/:id</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>유저 전체 게시글 불러오기</td>
    <td>GET</td>
    <td>/api/posts/user/:id?page=1?limit=10</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>카테고리별 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/category/:id?page=1?limit=10</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>해당 카테고리에 상속된 모든 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/category/all/:id?page=1?limit=10</td>
    <td></td>
    <td></td>
  </tr>
</table>
