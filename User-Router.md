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
    <td>회원가입</td>
    <td>POST</td>
    <td>/api/users/</td>
    <td></td>
    <td>
      email <br />
      nickname <br />
      password <br />
    </td>
    <td></td>
  </tr>
  <tr>
    <td>유저 정보 찾기</td>
    <td>GET</td>
    <td>/api/users/</td>
    <td></td>
    <td></td>
    <td>
      id <br />
      email <br />
      nickname <br />
    </td>
  </tr>
  <tr>
    <td>유저 비밀번호 조회</td>
    <td>POST</td>
    <td>/api/users/check</td>
    <td>x-access-token</td>
    <td>checkpassword</td>
    <td></td>
  </tr>
  <tr>
    <td>회원 정보 수정</td>
    <td>PATCH</td>
    <td>/api/users/</td>
    <td>x-access-token</td>
    <td>
      email <br />
      password <br />
      nickname <br />
      introduce <br />
      img(file)
    </td>
    <td></td>
  </tr>
  <tr>
    <td>회원탈퇴</td>
    <td>DELETE</td>
    <td>/api/users/:id</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
