<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#087f6b">
<title>Rollercoaster Capacity Tracker 3.3</title>
<style>
:root {
  font-family: system-ui, sans-serif;
  color: #172334;
  background: #ffffff;
}
* { box-sizing: border-box; }
body { margin: 0; padding: 15px; }
#rc33 { max-width: 640px; margin: auto; }
.card {
  background: #edf2f7;
  border-radius: 14px;
  padding: 14px;
  margin: 10px 0;
}
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
label {
  display: block;
  font-weight: 650;
  margin: 8px 0 5px;
}
input {
  width: 100%;
  padding: 11px;
  border: 1px solid #94a3b8;
  border-radius: 8px;
  background: white;
  color: inherit;
}
button {
  width: 100%;
  border:
