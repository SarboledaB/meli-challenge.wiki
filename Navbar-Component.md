# Navbar Component

![image](https://github.com/user-attachments/assets/483d8c06-463d-42d3-bd0b-fae3686c012b)

## **Overview**
The `Navbar` component serves as a minimal navigation bar, containing the Mercadolibre icon for branding or navigation purposes and a child component for a search bar. It provides a simple, responsive layouty.

Navbar

## **Usage**

### Basic Example:
```jsx
import Navbar from './components/Navbar/Navbar';

const App = () => (
  <Navbar/>
);
```

## **Styling**
Details about styling the component, including any CSS classes, themes, or style overrides.

| **Class Name**  | **Description**                                |
|------------------|-----------------------------------------------|
| `Navbar.scss` | Component styles             |

---

## **Dependencies**
List any external libraries, dependencies, or hooks used by the component.

- **Library**: `react-router-dom` (for routing)
- **Hook**: `useNavigate`

## **Child Components**

## Searchbar Component

### **Overview**

The `Searchbar` component is a  input field designed for searching within the application. Its responsive design ensures usability across different screen sizes.

### **Usage**

#### Basic Example:
```jsx
import Searchbar from './Searchbar/Searchbar';

const Navbar = () => {

  return (
    <nav className="ml-navbar">
      <div className="ml-navbar__container">
        <Searchbar />
      </div>
    </nav>
  );
};
```

### **Styling**
Details about styling the component, including any CSS classes, themes, or style overrides.

| **Class Name**  | **Description**                                |
|------------------|-----------------------------------------------|
| `Searchbar.scss` | Component styles             |

---

### **Dependencies**
List any external libraries, dependencies, or hooks used by the component.

- **Library**: `react-router-dom` (for routing)
- **Hook**: `useNavigate`, `useState`



