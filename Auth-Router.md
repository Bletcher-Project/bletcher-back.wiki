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
    <td>로그인</td>
    <td>POST</td>
    <td>/api/auth</td>
    <td></td>
    <td>
      id <br />
      password <br />
    </td>
    <td></td>
  </tr>
  <tr>
    <td>토큰 인증</td>
    <td>GET</td>
    <td>/api/auth</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>토큰 정보 체크</td>
    <td>GET</td>
    <td>/api/auth/check</td>
    <td>x-access-token</td>
    <td></td>
    <td></td>
  </tr>
</table>
