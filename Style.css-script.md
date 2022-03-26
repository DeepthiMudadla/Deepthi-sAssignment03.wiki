* {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
  font-size: 1rem;
  margin: 0;
  padding: 0;
}

a:link {
  text-decoration: none;
  color: royalblue;
}

a:visited {
  color: royalblue;
}

a:hover {
  color: royalblue;
}

a:active {
  color: royalblue;
}

.layout {
  margin: 0 auto;
  width: 1366px;
  height: 768px;

  display: grid;
  grid:
    "header header header" auto
    "leftSide body rightSide" 1fr
    "footer footer footer" auto
    / auto 1fr auto;
  gap: 8px;
}

.header {
  grid-area: header;
  padding: 20px;
}

.header > h1 {
  margin-bottom: 20px;
}

.leftSide {
  grid-area: leftSide;
  min-width: 200px;
  padding: 20px 0px 20px 0px;
}

.leftSide h2 {
  padding: 10px;
}

.body {
  grid-area: body;
  padding: 20px;
}

.search-input {
  padding: 10px;
  min-width: 360px;
}

.photo-grid-title {
  padding: 10px 10px 10px 0px;
}

.photo-grid {
  min-width: 700px;
  margin-top: 20px;
  display: grid;
  grid-template-rows: repeat(4, 1fr);
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;

}

.card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 7px;
  max-width: 150px;
}

.card p {
  text-align: center;
  margin-top: 10px;
}

.album-list {
  list-style: none;
  border: 1px solid #ddd;
  border-bottom: none;
}

.album-list li {
  cursor: pointer;
  padding: 10px;
  border-bottom: 1px solid #ddd;
}

.album-list li:hover {
  color: royalblue;
  background-color: aliceblue;
  border-radius: 7px;
}