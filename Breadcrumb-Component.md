# Breadcrum Component

![image](https://github.com/user-attachments/assets/ea089acf-d515-4410-ace9-ba52db8c99b9)

## **Overview**
The `Breadcrumb` component visually represents the navigation path through categories and subcategories. The component is dynamic, updating based on the current navigation state.

## **Props**
A list of props the component accepts, their types, default values, and a short description.

| **Prop**       | **Type**          | **Default**   | **Description**                                                                 |
|-----------------|-------------------|---------------|---------------------------------------------------------------------------------|
| `categories`      | `array` of string         | `[]`   | List of categories    |


## **Usage**

### Basic Example:
```jsx
import Breadcrum from '../../components/Breadcrum/Breadcrum';
import { CategoriesContext } from '../../hooks/CategoriesProvider';

const ProductList = () => {
  const { categories, setCategories } = useContext(CategoriesContext);

  return (
    <div className="ml-product-list">
      <Breadcrum categories={categories} />
      <div className="ml-product-list__container">
      </div>
    </div>
  );
};);
```

## **Styling**
Details about styling the component, including any CSS classes, themes, or style overrides.

| **Class Name**  | **Description**                                |
|------------------|-----------------------------------------------|
| `Breadcrum.scss` | Component styles             |

---


