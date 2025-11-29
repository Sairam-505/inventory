# inventory
store management for small businesses(DRAFT)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Store Shelf Management System</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f4f6f9;
    margin: 0;
    padding: 0;
  }
  header {
    background: #0056b3;
    color: white;
    padding: 20px;
    text-align: center;
    font-size: 26px;
    font-weight: bold;
  }
  .container {
    max-width: 1000px;
    margin: auto;
    background: white;
    margin-top: 25px;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
  }
  input, button {
    padding: 10px;
    width: 100%;
    margin: 6px 0;
    border-radius: 6px;
    border: 1px solid #ccc;
  }
  button {
    background: #007bff;
    color: white;
    font-weight: bold;
    cursor: pointer;
  }
  button:hover {
    background: #0056b3;
  }
  .section-title {
    font-size: 22px;
    margin-top: 25px;
    font-weight: bold;
  }
  .alert-box .list {
    background: #eef5ff;
    padding: 10px;
    border-left: 5px solid #007bff;
    margin-top: 10px;
    border-radius: 6px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
  }
  table th {
    background: #007bff;
    color: white;
    padding: 12px;
    position: sticky;
    top: 0;
  }
  table td {
    padding: 10px;
    background: #fafafa;
    border-bottom: 1px solid #ddd;
  }
  .badge {
    padding: 5px 10px;
    border-radius: 5px;
    color: white;
    font-size: 12px;
  }
  .badge-expire { background: #e74c3c; }
  .badge-low { background: #f39c12; }
  .badge-clear { background: #8e44ad; }
  .badge-nosell { background: #2c3e50; }
  .delete-btn {
    background: #d9534f;
    color: white;
    border: none;
    padding: 5px 10px;
    border-radius: 4px;
    cursor: pointer;
  }
</style>
</head>
<body>
<header>Store Shelf Management System</header>
<div class="container">

  <div class="section-title">Add New Item</div>
  <input id="name" placeholder="Item Name" />
  <input id="mdate" type="date" />
  <input id="edate" type="date" />
  <input id="initial" type="number" placeholder="Initial Stock" />
  <input id="sold" type="number" placeholder="Items Sold" />
  <button onclick="addItem()">Add Item</button>
  <button onclick="loadSample()">Load Sample Data</button>

  <div class="section-title">Alerts</div>
  <div id="alerts" class="alert-box"></div>

  <div class="section-title">Current Inventory</div>
  <table>
    <thead>
      <tr>
        <th>Item</th>
        <th>Stock</th>
        <th>Sold</th>
        <th>Current</th>
        <th>Status</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody id="inventory-table"></tbody>
  </table>

</div>

<script>
let items = [];

function addItem() {
  const item = {
    name: name.value,
    manufacture_date: mdate.value,
    expiry_date: edate.value,
    initial_stock: parseInt(initial.value),
    sold: parseInt(sold.value)
  };

  items.push(item);
  save();
  clearInputs();
  analyzeInventory();
}

function clearInputs() {
  name.value = mdate.value = edate.value = initial.value = sold.value = "";
}

function save() {
  localStorage.setItem("inventory", JSON.stringify(items));
}

function load() {
  const stored = JSON.parse(localStorage.getItem("inventory"));
  if (stored) items = stored;
  analyzeInventory();
}

function loadSample() {
  items = [
    { name: "Milk", manufacture_date: "2025-01-10", expiry_date: "2025-02-01", initial_stock: 30, sold: 15 },
    { name: "Bread", manufacture_date: "2025-01-25", expiry_date: "2025-02-05", initial_stock: 50, sold: 5 },
    { name: "Eggs", manufacture_date: "2025-01-15", expiry_date: "2025-03-01", initial_stock: 100, sold: 90 },
    { name: "Juice", manufacture_date: "2025-01-20", expiry_date: "2025-02-10", initial_stock: 40, sold: 10 }
  ];
  save();
  analyzeInventory();
}

function deleteItem(index) {
  items.splice(index, 1);
  save();
  analyzeInventory();
}

function analyzeInventory() {
  const today = new Date();
  let soonExpiring = [];
  let needRestock = [];
  let notSelling = [];
  let clearanceSale = [];

  const table = document.getElementById("inventory-table");
  table.innerHTML = "";

  items.forEach((item, index) => {
    const expiry = new Date(item.expiry_date);
    const daysToExpiry = (expiry - today) / (1000 * 60 * 60 * 24);
    const currentStock = item.initial_stock - item.sold;

    let status = "";

    if (daysToExpiry <= 15) {
      soonExpiring.push(item.name);
      status += `<span class='badge badge-expire'>Expiring Soon</span> `;
      if (item.sold <= item.initial_stock * 0.3) {
        clearanceSale.push(item.name);
        status += `<span class='badge badge-clear'>Clearance</span> `;
      }
    } else if (item.sold <= item.initial_stock * 0.3) {
      notSelling.push(item.name);
      status += `<span class='badge badge-nosell'>Not Selling</span> `;
    }

    if (currentStock <= item.initial_stock * 0.2) {
      needRestock.push(item.name);
      status += `<span class='badge badge-low'>Low Stock</span>`;
    }

    table.innerHTML += `
      <tr>
        <td>${item.name}</td>
        <td>${item.initial_stock}</td>
        <td>${item.sold}</td>
        <td>${currentStock}</td>
        <td>${status}</td>
        <td><button class='delete-btn' onclick='deleteItem(${index})'>Delete</button></td>
      </tr>`;
  });

  alerts.innerHTML = `
    <div class='list'><strong>Soon Expiring:</strong> ${soonExpiring.join(', ') || 'None'}</div>
    <div class='list'><strong>Clearance Sale:</strong> ${clearanceSale.join(', ') || 'None'}</div>
    <div class='list'><strong>Need Restocking:</strong> ${needRestock.join(', ') || 'None'}</div>
    <div class='list'><strong>Not Selling (Do NOT Restock):</strong> ${notSelling.join(', ') || 'None'}</div>
  `;
}

load();
</script>

</body>
</html>
