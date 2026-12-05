function App () {
    return <h1>Hello World</h1>
}
export default App;

import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
<App/>
 );
reportWebVitals();
import logo from './logo.svg';
function App() {
  return (
    <>
      <h3>ReactJS:</h3>
      <img src={logo} width="120" height="120" />
      <p>
        {" "}
        React is a JavaScript library for creating User Interfaces, open sourced
        to the world by Facebook and Instagram team in 2013.
        <br />
        React’s main goal is to make development of UI components easy and
        modular. It is intended to ease the process of building
        <br /> large applications using data that changes over time.
      </p>
    </>
  );
}
export default App;
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
<App/>
 );
reportWebVitals();
<h1> { Expression to be evaluated } </h1>
<h1> {" Content to be displayed "} </h1>

function App() {
  let count = 5;
  return (
    <>
      <h1>{count}</h1>
      <h2>{count * count}</h2>
    </>
  );
}
export default App;
function App() {
    let name = {
      firstName: "John",
      lastName: "Doe",
    };
    return (
      <>
        <h1>
          {name.firstName} {name.lastName}
        </h1>
      </>
    );
  }
  export default App;
  
function App() {
  return (
    <>
      <h1>Welcome to React</h1>
    </>
  );
}
export default App;
