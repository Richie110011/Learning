<!DOCTYPE html>
<html>
<head>
<style>
.pricing {
  width: 300px;
  margin: auto;
  background-color: #fff;
  box-shdow: 0 0 10px #ccc; /* ❌ Typo here */
  padding: 10px;
  text-align: left;
}

.title {
  font-size: 22px;
  font-weight: bold;
}

.price {
  font-size: 18px;
  color: green;
}

.features {
  list-style: none;
  padding-left: 0;
}

.features li {
  padding: 4px;
  border-bottom: 1px solid #eee;
}

.btn {
  background: blue;
  color: white;
  padding: 10px 20px;
  border: none;
  margin-top: 10px;
}

.btn:hover {
  background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
  <h2 class="title">Basic Plan<h2>  <!-- ❌ Closing tag wrong -->
  <p class="price">$9.99 /month</p>

  <ul class="features">
    <li>1 GB Storage</li>
    <li>Basic Support</li>
    <li>All Core Features</li>
  </ul>

  <button class="btn">Start Trial</button>
</div>

</body>
</html>
# Learning


<!DOCTYPE html>
<html>
<head>
<style>
.card {
  width: 300px;
  margin: 1rem auto;
  background-color: #fff;
  box-shadow: 0 0 10px #ccc;
  padding: 20px;
  border-radius: 10px;
  text-align: left;
  font-family: Arial, sans-serif;
}

.card-title {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.card-price {
  font-size: 18px;
  color: green;
  margin-bottom: 1rem;
}

.card-features {
  list-style: none;
  padding-left: 0;
  margin-bottom: 1rem;
}

.card-features li {
  padding: 6px 0;
  border-bottom: 1px solid #eee;
}

.card-btn {
  background: blue;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.card-btn:hover {
  background: darkblue;
}
</style>
</head>
<body>

<!-- Reusable Card Component -->
<div class="card">
  <h2 class="card-title">Basic Plan</h2>
  <p class="card-price">$9.99 /month</p>

  <ul class="card-features">
    <li>1 GB Storage</li>
    <li>Basic Support</li>
    <li>All Core Features</li>
  </ul>

  <button class="card-btn" onclick="selectPlan('Basic')">Start Trial</button>
</div>

<script>
  function selectPlan(plan) {
    alert(plan + " Plan Selected!");
  }
</script>

</body>
</html>
