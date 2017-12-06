## Création d'un serveur REST

```js
"use strict";

const express = require("express");
const app = express();

const data = [
  {
    device: "Frigo",
    averageConsumption: 300
  },
  {
    device: "Ordinateur",
    averageConsumption: 100
  },
  {
    device: "Machine à laver",
    averageConsumption: 3000
  },
  {
    device: "Sèche linge",
    averageConsumption: 3000
  },
  {
    device: "TV LCD",
    averageConsumption: 200
  }
];

// respond with "hello world" when a GET request is made to the homepage
app.get("/devices", (req, res) => {
  res.send(JSON.stringify(data));
});

app.post("/devices", (req, res) => {
  res.send("hello world");
});

app.put("/devices/:id", (req, res) => {
  res.send("hello world");
});

app.delete("/devices/:id", (req, res) => {
  res.send("hello world");
});

app.use(express.static("."));
console.log("Listen on port 3000");
app.listen(3000);
```