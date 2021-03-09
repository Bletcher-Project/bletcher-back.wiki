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
    <td>게시글 생성</td>
    <td>POST</td>
    <td>/api/posts/</td>
    <td>x-access-token</td>
    <td>
      title <br />
      description <br />
      is_public <br />
      user_id <br />
      image_id <br />
      category_id <br />
    </td>
    <td></td>
  </tr>
  <tr>
    <td>게시글 수정</td>
    <td>PUT</td>
    <td>/api/posts/:id</td>
    <td>x-access-token</td>
    <td>
      title <br />
      description <br />
      is_public <br />
      category_id <br />
    </td>
    <td></td>
  </tr>
  <tr>
    <td>게시글 삭제</td>
    <td>DELETE</td>
    <td>/api/posts/:id</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>모든 게시글 최신순 불러오기</td>
    <td>GET</td>
    <td>/api/posts/</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>특정 게시글 불러오기</td>
    <td>GET</td>
    <td>/api/posts/:id</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>메인 페이지 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/main/:userid</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>유저 전체 게시글 불러오기</td>
    <td>GET</td>
    <td>/api/posts/user/:id</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>카테고리별 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/category/:id</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>해당 카테고리에 상속된 모든 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/category/all/:id</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>현재 로그인한 사용자의 즐겨찾기 게시물 가져오기 (즐겨찾기 추가한 최신순)</td>
    <td>GET</td>
    <td>/api/posts/my/favorites</td>
    <td>x-access-token</td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>펀딩중인 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/funds/ongoing</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  <tr>
    <td>펀딩 끝난 게시글 가져오기</td>
    <td>GET</td>
    <td>/api/posts/funds/end</td>
    <td></td>
    <td></td>
    <td>
      page <br />
      limit <br />
    </td>
  </tr>
  
</table>

### Default Value

- page = 1
- limit = 10