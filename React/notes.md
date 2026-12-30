# React

## Facts
- React is a JavaScript library for building user interfaces.
- React uses a combination of JavaScript, HTML-like syntax (JSX), and CSS.
- React DOM provides different APIs for rendering: Client API, Server API, Static API.
- React has Legacy API
- Props look like HTML attributes, but they are JS objects passed into a component.
- Props customize a component by giving it data, options, or behavior from the outside.
- React JSX uses expressions, not statements.
- If user interaction or async data causes UI update → React lifecycle concept. If you changing source code it causes UI update → Dev tooling concept.
- In React, anything that can change and affect what the user sees should usually be represented by state.
- Render and re-render happen at runtime while the user is using the application, when reactive data changes (such as state, props, context, or async results), not when the developer edits source code during development.
- Re-rendering and browser refresh are not the same. Re-render means:React runs your component function again to update UI. React updates the UI (component or parts of it) when state/props change. Only the necessary parts change. Page does not reload. Browser refresh is not involved.
- State/props change → React re-renders → Then React updates DOM.
- state change → React component runs again (re-render) → Virtual DOM compare → Real DOM update (only changed parts).
- Browser refresh means:Whole React app is destroyed and started again.
- Mounting does NOT mean you coded the component before or placed it in a layout. Mounting happens at during runtime when React puts the component into the DOM. If you refresh browser mounting always happen. If you refresh browser mounting always happen so re-render always happen. 
- Before ```return```: JavaScript world.
Normal JavaScript rules apply (statements like if, for, variable declarations, functions, etc.).
Inside ```return ( ... )```: JSX world.
JSX only allows expressions (things that produce values), not statements like if or while.
- ```set``` is a built-in function provided by Zustand for updating the store.
- Real values are passed to functions through JSX expressions (often in event handlers).
- ```get()``` is a Zustand built-in function. When called, it returns the entire current store state object, which can then be destructured.
- JSX needs one parent element.
- How you USE something depends on how it was DEFINED. This rule applies when recalling object keys (e.g. state, props, stores). Example: Defined as data → use it as data, Defined as function → call it with ().
- It is recommended to use ```htmlFor``` in React Hook Form.
- JSX borrowed HTML’s attribute rules for string literals.
- JSX borrows the look of HTML, but it is JavaScript.
- To pass data as a prop, JSX must use propName={value} syntax. Example: item={item} is required to pass the item data.
- When passing props, if another component needs the same data, that component must receive it as a parameter (prop).
- Components push data into Zustand, and other components read that data by subscribing to the store.
- A component watches Zustand, and if the subscribed state changes, the component re-renders.
- In React Hook Form, a resolver is a function that lets an external validation library (like Zod) validate form data and return errors in the format React Hook Form understands.
- ```formData``` validate form values.
- ```formData``` is simply the collected and validated data from your form at the moment the user clicks submit. 
- Inside JSX you can no longer declare variables.
- React follows a simple rule: JSX treats lowercase tags as strings (HTML elements), while PascalCase identifiers are treated as custom React components.
- `useState` creates the state with an initial value and gives me two things: the current `state` (read-only) and `setState`, which updates the state.
- ```useEffect``` runs after React finishes rendering the UI.
- ```useEffect``` is not for interactivity.
- ```useEffect``` really means “After render is finished and DOM is updated… now you can safely do real world actions.”
- A side effect is an interaction with something React does not control. ```useEffect``` is one way (but not the only way) to handle side effects.
- Vite Server runs on port 5173 by default.
- Controller is from react hook form. Controller is used to integrate controlled or custom components (date pickers, calendars, UI libraries) with React Hook Form when register cannot be used.
- useEffect handles custom side effects, while Controller handles custom UI components.
- You can't declare inside JSX.
- Data sometimes come from prop passing after mapping. Example: ```data.data.map((el: CategoryDetailType)=>(<CategoryTableRow key={el.id} category={el} />)``` category={el} is data passing.
- ```users.map(user => (<input key={user.id} value={user.name} />))``` user.name is taken from each object inside the users array during each iteration of .map().
- React does not save component execution or local variables. But it saves state, refs, and previous render tree so it can manage UI updates efficiently.
- ```useRef``` value persists across re-renders because React keeps the same ref object. The value only resets when the component unmounts, such as during route change, conditional removal, key change, or browser refresh.
- ```useRef``` acts like a persistent storage box attached to a component. It keeps values across re-renders but does not trigger rendering. Other logic such as state updates, effects, or event handlers may read from or write to it.
- useState → storing value AND telling React to update UI, useRef → storing value WITHOUT telling React anything.
- When state/props change → that mounted component re-renders. If a component is already mounted in the DOM, and its state changes or its props change, React will re-run that whole component function.
- React ```key``` helps React uniquely identify list elements during reconciliation to update DOM efficiently and correctly.
- `map()` does not require a key. React requires a key when rendering a list of JSX elements so it can uniquely identify each element between renders.
- React reuses DOM nodes when keys are missing, causing previous content to be overwritten instead of properly removed.
- ```key``` is for React internal list identity. It helps during Reconciliation React uses it to know: which item stayed, which item moved, which item got removed.
- ```<UserCard name={name} />``` Send name data from parent → child component. Child receives: props.name. This is component communication.
- Controlling an input ```<input value={user.name} />``` Meaning: Tell the input what text it should display. This is UI control (form state). This ```value``` prop belongs to the <input> element, and the input should display that value.
- Parent component passing props and child receiving props → the prop name must be the same. After the child receives the prop, it can be destructured and renamed locally.
- Hydration is the process of loading saved data (e.g. from localStorage) and putting it back into your app state.
- State and functions are different. State = data, Function = action.
- React UI is driven by state changes.
- Don’t rely only on Next.js error overlay Next.js error messages usually show the symptom, not the real cause. Example: Cannot read properties of undefined (reading 'data') real cause was actually: 405 Method Not Allowed. Use: Chrome DevTools, Network tab, Console, Request/Response inspector.
- Understand data.data. Example: `const { data } = useSWR(url, fetcher);` Then: `data.data` Explanation: first `data` part mean SWR response variable, second `data` part mean	backend JSON field.
- When building reusable React components, avoid hardcoding content that may vary between different pages or features. Instead of: `<AlertDialogDescription> Are you sure you want to delete this banner? </AlertDialogDescription>` Pass the content as a prop: `<AlertDelete description="Are you sure you want to delete this banner?"/>` The reusable component receives the value through props: `type Props = {description:string;};` `function AlertDelete({ description }: Props) {return (<AlertDialogDescription>{description}</AlertDialogDescription>);}`
- `triggerClassName` → Optional Tailwind classes passed from the parent component.
- `variant: variant ?? "secondary"` → Use the provided variant; otherwise use `"secondary"`.
- `size: size ?? "xs"` → Use the provided size; otherwise use `"xs"`.
- Common Immutable Operations in React: Add an item → Use array spread (`[...array, newItem]`) to create a new array. Update an item → Use `map()` to create a new array and replace the matching item with a new object. Remove an item → Use `filter()` to create a new array without the matching item. Find an item → Use `find()` to retrieve a single matching item. Copy an object → Use object spread (`{ ...object }`) to create a new object.
- Common React Methods and What They Return: Array spread (`[...array]`) → Returns a new array. Object spread (`{...object}`) → Returns a new object. `map()` → Returns a new array. `filter()` → Returns a new array. `find()` → Returns one object/value (or undefined if not found). `reduce()` → Returns any value, depending on what you return (object, array, number, string, etc.). `sort()` → Returns the same array after sorting it (mutates the original array unless you copy it first). `forEach()` → Returns undefined (used for side effects, not creating new data).
- React prefers immutable updates, so avoid modifying the original arrays and objects directly. Instead, create new arrays or objects when updating state.
- Development rendering → Happens when you edit and save your code. Next.js/Vite performs Fast Refresh (development only).
- React rendering → Happens when the data a component depends on changes (state, props, context, or subscribed store).
- `setState()` → Schedules a re-render of the component that owns that state.
- React re-runs the entire component function, not just the line where `setState()` was called.
- `State` is a variable that stores a value. If that value is an object or array, then it stores a reference to that object or array in memory.
React and Zustand store the current state value. If that value is an object or array, they store a reference to it. When you update state, you should create a new object or array instead of mutating the existing one. React and Zustand detect the new reference to know that the state has changed.
- When updating an object, you need to specify the key you want to update. Example: `{ ...item, qty: cart.qty + 1 }`.
- When adding a new item, you don't need `map()`. You can simply spread the existing array and add the new item. Example: `[...items, newItem]`.
- Mental model: If I want to update an existing item, I need to create a new object using the object spread. Example: `{ ...item, price: item.price + 1 }`. If the item doesn't exist and I want to add it, I need to create a new array using the array spread. Example: `[...items, newItem]`.
- A custom hook is just a JavaScript function. Variables created inside the hook are in the local scope, so they cannot be accessed from outside unless they are returned.
- React components `return` JSX for React to render.
- For event props like `onClick` and `onSubmit`, you need to pass a function reference. That function can either be a helper function you define in the component, like `handleClick` or `handleSubmit`, or a function you get from somewhere else, such as a Zustand store, a custom hook, or a prop, and pass it directly.
- A controlled component has its state managed by React, while an uncontrolled component manages its own state internally, usually through the DOM.
- A controlled component uses `useState` to manage its value, while an uncontrolled component manages its value internally without using useState.
- The Render Props pattern is a React pattern where a component receives a function as a prop and uses it to render UI.
- A data table displays structured data in the frontend UI, often retrieved from the backend.
- React Hook Form provides isLoading and other form states through formState to track form activity and loading status.
- Hooks allow developers to reuse logic through built-in React hooks, custom hooks, and pre-built hooks from third-party libraries.
- Tools and AI-assisted workflows can help convert existing Next.js/React code into React Native-compatible code.
- Expo provides a framework and development tools for building React Native applications.

## Syntax
**JSX → Under the Hood**
```js 
React.createElement(type, props, children);
```
- type → HTML tag or component
- props → JS object containing data
- children → nested UI
- React uses this to build the Virtual DOM tree.


**```&&``` (logical AND) — conditional rendering**
```jsx
{loading && <p>Loading...</p>}
```
- If loading is true → React renders <p>Loading...</p>
- If loading is false → React renders nothing
- ```&&``` is for render or not render


**```? :``` (ternary) — conditional choice**
```jsx
{loading ? <p>Loading...</p> : <p>Done</p>}
```
- If loading is true → show first part
- If loading is false → show second part
- ```? :``` is for render this or that


**Suppressing Hydration Error**
```jsx
<span suppressHydrationWarning>
  {value}
</span>
```
- `suppressHydrationWarning` hides hydration mismatch warnings for that element
- Useful for client-only values like localStorage, dates, and random values


**React Hook Form define**
```jsx
 const {
    register, // connects inputs
    handleSubmit, // handles validation + submit
    formState: { errors }, // validation errors
    reset, // resets form state
  } = useForm();
```
- This calls the useForm() hook then destructures useful tools returned by React Hook Form.


**React Hook Form Object passing**
```jsx
 const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm();

  const onSubmit = (data) => {
    const newProductId = products[products.length - 1].id + 1;
    const newProduct = {
      id: newProductId,
      title: data.new_product_name,
      price: data.product_price,
      category: data.category,
      image: `/images/${newProductId}.png`,
    }
};
```
- React Hook Form creates an object and PASSES it to the parameter that it calls ``` ( ) ```, specifically: onSubmit, validation resolvers callbacks that RHF owns. The parameter itself never changes. It’s just a variable name.


**Normal React Component (manual children wrapping)**
```tsx 
// features/dashboard/DashboardPage.tsx
import LayoutShell from "./LayoutShell";

export default function DashboardPage() {
  return (
    <LayoutShell>
      <h1>Dashboard</h1>
    </LayoutShell>
  );
}
```
```tsx 
// features/dashboard/LayoutShell.tsx
export default function LayoutShell({
  children,
}: {
  children: React.ReactNode;
}) {
  return <main>{children}</main>;
}
```
- ```children``` must be explicitly wrapped and passed.


**Layout Hierarchy**
```tsx
function HeroLayout({ children }: Props) {
  return (
    <>
      <Header />          // fixed layout element
      <HeroSection />     // fixed landing section
      {children}          // dynamic sections injected here
    </>
  );
}
```
- HeroLayout is a wrapper (parent layout)
- Header and HeroSection are owned / controlled by the layout
- Anything passed between <HeroLayout> ... </HeroLayout> becomes children
- If a route uses HeroLayout, then Header and HeroSection will also be rendered automatically, because they are fixed elements defined inside the layout


**Prop passing**
```ts
data.data.map((el: CategoryDetailType) => (
  <CategoryTableRow key={el.id} category={el} />
))
```
- ```category={el}``` category comes from props and it is defined by child


**payload**
```ts
export const categoryCreateFormSchema = z.object({
  title: z.string().min(1, "Title is required"),
  stay_here: z.boolean(),
  confirm: z.boolean().refine((val) => val === true, {
    message: "You must check to create new category",
    path: ["confirm"],
  }),
});

function useCategoryCreate() {
  const form = useForm<CategoryCreateFormValues>({
    resolver: zodResolver(categoryCreateFormSchema),
    defaultValues: {
      title: "",
      stay_here: false,
      confirm: false,
    },
  });

  const router = useRouter();

  const onSubmit = async (formData: CategoryCreateFormValues) => {
    try {
      const { stay_here, confirm, ...payload } = formData;
      const res = await storeCategory(payload);
      const json = await res.json();
```
- ``` const { stay_here, confirm, ...payload } = formData;``` this is the data I am sending to backend
- ```...payload``` can be renamed. It is a variable 
- ```...payload``` is born from ```formData```
- ```const res = await storeCategory(payload);``` it is sending data from frontend to backend
- ```formData``` is from react hook form
- Because resolver connects Zod validation to React Hook Form, I could reuse the values from schema above


**React Rendering Pattern — Mapping Data to Components**
- Example 1:
```tsx
data.data.map((el: CategoryDetailType) => (
  <CategoryTableRow key={el.id} category={el} />
))
```
- Example 2:
```tsx
data.data.map((el: CategoryDetailType) => (
  <CategoryTableRow key={el.id} categoryId={el.id} categoryTitle={el.title} />
))
```
- Example 3:
```tsx
data.data.map(({ id, title }: CategoryDetailType) => (
  <CategoryTableRow key={id} id={id} title={title} />
))
```
- ```.map()``` always loops the whole array (each object per iteration)
- In Example 1: pass the entire object as a prop
- In Example 2: pass selected properties from the object
- In Example 3: destructure properties inside the map and pass them


**React Data Flow Principle — Mapping Data to Child Components**
```tsx
<div className=" grid gap-4 md:grid-cols-3 lg:grid-cols-4">
      {data?.data.map((menu: MenuDetailType) => (
        <SaleMenuListItem key={menu.id} menu={menu} />
      ))}
    </div>

type Props = {
  menu: MenuDetailType;
};
```
- Parent component receives array data (e.g. from backend / state)
- ```.map()``` loops the array and gives one item per iteration
- Each item is passed as props to a child component
- menu={menu} each mapped data is passed as props to another component (child component)
- Child component then renders one UI unit using that data


**One-Liner Function**
```js
const result = products.filter(
  (product) => product.price > 3000
);
```
- Use when the logic is simple and only used once.
- Short and simple.
- Easy to read for small logic.
- Common in React applications.


**Reusable Function**
```js
const getPriceGreaterThan = (minPrice) => {
  return (item) => item.price > minPrice;
};

const result = products.filter(
  getPriceGreaterThan(3000)
);
```
- Use when the same logic is used multiple times.
- Reusable.
- Reduces duplicated code.
- Easier to maintain when logic becomes complex.

## Terminal Commands
### Day.js

**Install Day.js**
```bash
npm install dayjs
```
- This command install Day.js.

## Tools
- unDraw is svg picture tool. It can customize color according to your web color.
- RealFaviconGenerator is a tool that generates favicon files and HTML markup for different browsers and platforms.

## My Confusion & Understanding

-Confusion: Does destructuring use the initial state? 

Understanding: My confusion was thinking destructuring used the previous empty state.
In reality, Zustand updates state first, then React re-renders and passes the updated data.








