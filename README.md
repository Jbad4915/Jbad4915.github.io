<html>
  <head>
    <meta charset = "UTF-8">
    <style>
      p {
        font-family: serif;
        font-size: 100px;
        color: white;
      }

      body {
        background-color: black;
      }

      .text {
        border: 10px solid red;
        margin: 10px auto;
        width: fit-content;
        height: 90px;
        position: absolute;
        top: 100px;
        right: 100px;
      }
    </style>
  </head>
  <body>
    <a href = "#td" target = "_blank"><p>Hi</p></a>
    <P>What's shaking? <br>
      This is amazing
    </P>

    <div class = "text">   
        <table>
          <thead>
            <tr>
              <th>Column one</th>
              <th>Column two</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Info 1</td>
              <td id = "td">Info 2</td>
            </tr>
          </tbody>
        </table>
    </div>
  </body>
</html>
