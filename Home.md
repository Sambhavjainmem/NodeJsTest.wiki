Welcome to the NodeJsTest wiki!


Question - 2. Node.js
Create a simple Node.js Rest API which provides data about customers. You are supposed to follow the following conditions: 1) Create a customers.json file with multiple customers. Sample customer data. { id: 1, first_name: 'Aman', last_name: 'Gupta', city: 'Ahmedabad', company: 'SublimeDataSystems' } or You can use database of your choice and add the sample data in it. 2) Create a list API with search by first_name, last_name and city with pagination. 3) Create an API to get single customer data by its id. 4) Create an API to list all the unique cities with number of customers from a particular city. 5) Create an API to add a customer with validations. All fields required and the city and company should already exists for an existing customer. No new city or company can be added. ** Submit a Repo link after completing the test 

Code- 

 
 //customers.json file
 
 
 [
  {
    "id": 1,
    "first_name": "Aman",
    "last_name": "Gupta",
    "city": "Ahmedabad",
    "company": "SublimeDataSystems"
  },
  {
    "id": 2,
    "first_name": "John",
    "last_name": "Doe",
    "city": "New York",
    "company": "Acme Inc."
  },
  {
    "id": 3,
    "first_name": "Jane",
    "last_name": "Doe",
    "city": "Los Angeles",
    "company": "Acme Inc."
  },
  {
    "id": 4,
    "first_name": "Bob",
    "last_name": "Smith",
    "city": "San Francisco",
    "company": "BigCo"
  }
]


// Create a list API with search by first_name, last_name and city with pagination.
javascript

const express = require('express');
const customers = require('./customers.json');

const app = express();
const port = 3000;

app.get('/customers', (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const searchTerm = req.query.search || '';

  const startIndex = (page - 1) * limit;
  const endIndex = page * limit;

  const filteredCustomers = customers.filter(customer => {
    return (
      customer.first_name.toLowerCase().includes(searchTerm.toLowerCase()) ||
      customer.last_name.toLowerCase().includes(searchTerm.toLowerCase()) ||
      customer.city.toLowerCase().includes(searchTerm.toLowerCase())
    );
  });

  const paginatedCustomers = filteredCustomers.slice(startIndex, endIndex);

  res.json({
    totalResults: filteredCustomers.length,
    currentPage: page,
    totalPages: Math.ceil(filteredCustomers.length / limit),
    customers: paginatedCustomers,
  });
});

app.listen(port, () => {
  console.log(`App listening at http://localhost:${port}`);
});




//Create an API to get single customer data by its id. 
javascript
 
 app.get('/customers/:id', (req, res) => {
  const customerId = parseInt(req.params.id);
  const customer = customers.find(customer => customer.id === customerId);

  if (!customer) {
    return res.status(404).json({ message: 'Customer not found' });
  }

  res.json(customer);
});


//Create an API to list all the unique cities with number of customers from a particular city.

app.get('/cities', (req, res) => {
  const cities = {};

  customers.forEach(customer => {
    if (!cities[customer.city]) {
      cities[customer.city] = 1;
    } else {
      cities[customer.city]++;
    }
  });

  res.json(cities);
});



