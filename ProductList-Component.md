# product list Component

![image](https://github.com/user-attachments/assets/0a45732a-63bd-4354-8c6d-7da71f323eff)

## **Overview**

The `ProductList` component displays the list of product results, in an organized and responsive way.

## **Usage**

### Basic Example:
```jsx
import ProductList from './pages/ProductList/ProductList.jsx';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
      <BrowserRouter>
        <Routes>
          <Route path="/items" element={<ProductList />} />
        </Routes>
      </BrowserRouter>
  );
}

export default App;
```

## **Styling**
Details about styling the component, including any CSS classes, themes, or style overrides.

| **Class Name**  | **Description**                                |
|------------------|-----------------------------------------------|
| `ProductList.scss` | Component styles             |

---

## **Dependencies**
List any external libraries, dependencies, or hooks used by the component.

- **Library**: `react`, 
- **Hook**: `useLocation`, `useState`, `useContext`
- **services**: `productService`
- **component**: `Breadcrumb`

## **Child Components**

## ProductItem Component

![image](https://github.com/user-attachments/assets/2e5eab91-f0fa-4cad-bc8d-d58227b6d3d8)

### **Overview**

The `ProductItem` component displays the product information and image.

### **Props**
A list of props the component accepts, their types, default values, and a short description.

| **Prop**       | **Type**          | **Default**   | **Description**                                                                 |
|-----------------|-------------------|---------------|---------------------------------------------------------------------------------|
| `product`      | `object` of product         | `{}`   | Product information   |


### **Usage**

#### Basic Example:
```jsx
const ProductList = () => {
  const [products, setProducts] = useState(null);


  return (
    <div className="ml-product-list">
      <div className="ml-product-list__container">
        {products.map((product) => (
          <ProductItem key={product.id} product={product} />
        ))}
      </div>
    </div>
  );
};
```

### **Styling**
Details about styling the component, including any CSS classes, themes, or style overrides.

| **Class Name**  | **Description**                                |
|------------------|-----------------------------------------------|
| `ProductItem.scss` | Component styles             |

---

### **Dependencies**
List any external libraries, dependencies, or hooks used by the component.

- **Library**: `react-router-dom` (for routing)
- **Hook**: `useNavigate`, `useState`



