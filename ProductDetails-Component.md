# product details Component

![image](https://github.com/user-attachments/assets/d14a0139-f71d-41d9-bdb1-fc9de11472e5)

## **Overview**

The `ProductDetails` component displays the product information and image, in an orderly and responsive way.

## **Usage**

### Basic Example:
```jsx
import ProductDetails from './pages/ProductDetails/ProductDetails.jsx';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
      <BrowserRouter>
        <Routes>
          <Route path="/items" element={<ProductDetails />} />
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
| `ProductDetails.scss` | Component styles             |

---

## **Dependencies**
List any external libraries, dependencies, or hooks used by the component.

- **Library**: `react`, 
- **Hook**: `useParams`,`useState`, `useContext`
- **services**: `productService`
- **component**: `Breadcrumb`
