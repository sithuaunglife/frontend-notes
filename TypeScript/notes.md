# TypeScript

## Facts
- If a type is reused or represents domain data → put the ```types``` file outside (global). If a type is local and disposable → keep the ```types``` file inside the feature.
- Types files are written in PascalCase to represent models or contracts, not runtime values, and to distinguish them from functions and variables.
- Zod pattern: Schema (rules) -> Types (z.infer) -> Form (useForm<T>) -> Defaults (must match T)
- ```export type UserEditFormValues = z.infer<typeof profileEditFormSchema>``` ```UserEditFormValues``` is just a custom name for the type. ```z.infer<typeof profileEditFormSchema>``` generates a reusable TypeScript type from the Zod schema that can be used anywhere in the project. It is often placed in a ```types``` file for global reuse. It is most commonly used for form handling and API requests.
- TypeScript disappears at runtime. It only performs type checking during compile time.
- Most shared domain types (like User) are defined once and connected through the Zustand store, so components can reuse them without redefining the types.
- A generic type acts as a placeholder that adapts to whatever specific type is provided to it when used.
- ```<T>``` is a generic type parameter that serves as a placeholder and becomes whatever specific type is passed to it when the generic is used.
- If a field exists in the Zod schema, it must: exist in the UI (Controller / input), exist in defaultValues, exist in the TypeScript type, use the exact same name everywhere. If the schema requires a field that is not rendered in the UI: Validation will fail, onSubmit will not run, It will feel like the button is “not clickable”.
- When creating reusable components or functions always type them.
- Use typescript annotation when typeScript cannot infer type, defining component props / function contracts, Inference is too loose (any, empty array).
- In typescript - ```:``` → type a variable, ```<T>``` → configure a generic function.
- ```:``` just says - This variable thing has this type. ```<T>``` just says - This thing is generic and needs a type supplied.
- ```:``` is for declaring a variable ```id: number``` / parameter / return ```(): Promise<Response>``` type.
- ```<T>``` defines a flexible type placeholder that values in the function will become, while ```:``` enforces that parameters and returns must follow a specific type or shape.
- If the generic already has a concrete type, it must follow that type. Example: ```Promise<Response>```. Here ```Response``` is already defined, so the Promise must resolve to a `Response`. But with: ```Promise<T>``` ```T``` is a placeholder type that is not defined yet. It will be replaced later with a specific type when the function is used.
- ```<T>``` declare placeholder, ```Promise<T>``` generic container, ```Promise<Response>``` container filled with Response.
- Typescript is like a security guard checking codes not turn the code into something.
- TypeScript mainly improves DX (Developer Experience).
- TypeScript is telling the data that it must be this shape not passing value.
- Resolver is the bridge between React Hook Form and Zod schema.
- Without resolver it is TypeScript only (compile-time safety). With resolver Runtime validation happens.
- You can create real data in UI. When a user: types into an input, clicks a checkbox, selects from a dropdown that creates real JavaScript values in memory. When I use data with form field it create real data.
- Payload is the actual data being sent. It is usually an object. Example: {id: "1", category: "juice"} this object is the payload.
- Every time you see ```type``` key remember it is type checking and only exist at compile time only. After compiling it is finish. It is not passing value.
- Why Generics ```<T>``` Exist is to let Library cannot know: your API response, your store state, your form fields so they build flexible typed systems.
- You use Props type when you are defining a component function (Before return). Not inside component usage.
- `:` → "This value must be this shape.", `<T>` → "I don't know the shape yet; tell me later.".
- I noticed that `<>` is mostly used to define the overall shape for generic libraries and hooks, while `:` is mostly used when typing parameters, especially during prop destructuring.
- Don't confuse generic types `<>` with parameter types `:`. Generic types are usually used to provide the overall shape to a generic library, hook, or utility, while parameter types are used to define the shape of the data being passed into a function during development.
- You can use `[]` to indicate to TypeScript that this type is an array of `CategoryDetailType` objects. Use it when the data contains multiple items. Example: `categories: CategoryDetailType[];` ` categories: [{ id: 0, title: "All" }, { id: 1, title: "Bread" }, { id: 2, title: "Cake" }],`.
- React Props Typing: If data is defined inside a component, it does not need a props type. When that data is passed to a child component as props, the child must define a props type to describe the data it receives. The parent simply passes the data; the child is responsible for typing the received props.
- `.nullable()` tells Zod/TypeScript that the value can be null, making the inferred type `T | null`.
- `interface` is commonly used for component props and object contracts.
- `type` is commonly used for unions, utility types, and more complex type definitions.

## Syntax
**Void**
```ts
function logMessage(message: string): void {
  console.log(message)
  return; // allowed (no value returned)
}
```
- ```void``` means a function does not return any value using the return keyword (it may have return; but not return something).


**Zod + TypeScript Type Flow**
```tsx 
export const customerSchema = z.object({
  name: z.string().min(1, "Name is required"),
  email: z.string().email("Invalid email"),
  phone: z.string().min(7, "Phone number is too short"),
  dateOfBirth: z.coerce.date({
    required_error: "Date of birth is required",
  }),

  gender: z.enum(["male", "female", "other"], {
    required_error: "Please select a gender",
  }),

  address: z.string().min(5, "Address is required"),

  acceptTerms: z.literal(true, {
    errorMap: () => ({ message: "You must accept the terms" }),
  }),
});

export type CustomerFormValues = z.infer<typeof customerSchema>; //This get the schema type from above, CustomerFormValues is passed below function.

const onSubmit = async (data: CustomerFormValues) => {         //<CustomerFormValues is used as type checker>
    try {
      await updateProfile({
        name: data.name, // include only what the API expects
      });

      console.log("Profile updated successfully");
    } catch (error) {
      console.error(error);
    }
  };
```
- Define schema with Zod
- Handles runtime validation.
- Use z.infer<typeof schema> → Generates a TypeScript type from the schema.
- Use that type in functions (e.g., onSubmit) → Provides compile-time type checking.


**Destructuring Typed Props**
```ts
type Props = {
  category: CategoryDetailType;
};

function CategoryTableRow({ category: {id, title, created_at, user}}: Props)
```
- ```Props``` is an object
- It has a property called ```category```
- The value of that property must follow ```CategoryDetailType```
- TypeScript understands: category has id, category has title, category has created_at, category has user because ```CategoryDetailType``` defines those fields.
- I define ```category: CategoryDetailType``` so TypeScript knows the shape of ```category```. Because TypeScript knows the shape, I am allowed to destructure its fields safely.


**Type Annotation**
```ts
type MenuDetailType = { 
  id: number
  name: string
}

{data?.data.map((menu: MenuDetailType) => (
  <SaleMenuListItem key={menu.id} menu={menu} />
))}
```
- ```MenuDetailType``` is a blueprint (object structure contract)
- TypeScript checks at compile time whether ```menu``` matches this structure
- If mismatch → TypeScript shows error before runtime
- You can't do like this menu.id to menu.Id since Id is not defined inside the MenuDetailType property
- menu → MenuDetailType (whole object)
- menu.id → number (property type defined inside MenuDetailType)
- menu.name → string


**Generic Type <T>**
```ts
type ProfileState = {
  profile: User | null;
  setProfile: (user: User) => void;
  clearProfile: () => void;
};

export const useProfileStore = create<ProfileState>()(
  persist(
    (set) => ({
      profile: null,

      setProfile: (user) => set({ profile: user }),

      clearProfile: () => set({ profile: null }),
    }),
    {
      name: "profile-storage",
    },
  ),
);
```
- Generic is placeholder type
- Library / function doesn’t know your data shape
- Real type will be decided later by developer
- You provide it later using ```<>```
- Most of the Generic are already written by library author so you just need to fill their placeholder generic ```<T>``` to with your type <ProfileState> to fill their placeholder
- You can see Generic type mostly in library and hooks.
- If you are going to write your own generic you have to buld your own generic ```<T>```
- The <ProfileState> defines the expected shape of the entire store, so TypeScript validates that `profile` `setProfile` and `clearProfile` match that shape.


**Typing in .map() (TypeScript + React)**
- Example 1: 
```ts
data.data.map((el: CategoryDetailType) => (
  <CategoryTableRow key={el.id} category={el} />
))
```
- Example 2:
```ts
const categories: CategoryDetailType[] = data.data;

categories.map((el) => (
  <CategoryTableRow key={el.id} category={el} />
));
```
- Example 3:
```ts
type CategoryTableRowProps = {
  category: CategoryDetailType;
};

function CategoryTableRow({ category }: CategoryTableRowProps) {
  return <div>{category.name}</div>;
}
```
- You can type your data in three ways.
- Type at the source or component level, not inside .map() unless necessary.


**Omit**
```ts
export type CategoryStorePayloadValues = Omit<
  CategoryCreateFormValues,
  "confirm" | "stay_here"
>;
```
- Omit<Type, Keys>
- From CategoryCreateFormValues remove "confirm" and "stay_here" at type level only
- Creates a new type without those fields
- Does not remove values at runtime

## Terminal Commands
### Terminal tool name 1

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description


### Terminal tool name 2

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description

## Tools
- Notes

## My Confusion & Understanding

-Confusion:Example note

Understanding:Example note

-Confusion:Example note

Understanding:Example note




