<h2>Endpoints — Anúncios</h2>
<table>
  <tr>
    <th>Método</th>
    <th>Endpoint</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/ads/new</td>
    <td>Lista anúncios novos</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/ads/{id}</td>
    <td>Obtém um anúncio pelo ID</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/api/v1/ads/{id}</td>
    <td>Atualiza um anúncio</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/api/v1/ads/{id}</td>
    <td>Deleta um anúncio</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/ads/donor/{donorId}</td>
    <td>Lista anúncios por doador</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/ads/recycle/{recyclerCode}/history</td>
    <td>Histórico de coletas do reciclador</td>
  </tr>
  <tr>
    <td>PATCH</td>
    <td>/api/v1/ads/{id}/conclude</td>
    <td>Conclui um anúncio</td>
  </tr>
</table>

<h2>Endpoints — Recicladores</h2>
<table>
  <tr>
    <th>Método</th>
    <th>Endpoint</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/recyclers</td>
    <td>Lista todos os recicladores</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/recyclers/{id}</td>
    <td>Busca reciclador por ID</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/api/v1/recyclers/{id}/materials</td>
    <td>Atualiza materiais aceitos</td>
  </tr>
</table>

<h2>Endpoints — Imagens</h2>
<table>
  <tr>
    <th>Método</th>
    <th>Endpoint</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/v1/files/{filename}</td>
    <td>Retorna a imagem armazenada</td>
  </tr>
</table>
