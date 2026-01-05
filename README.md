<h1 align="center">React Router Notes</h1>

- [Getting started to React Routing:](#getting-started-to-react-routing)
- [Nested Routing:](#nested-routing)
    - [Difference between children props in react \&  Outlet component in react router:](#difference-between-children-props-in-react---outlet-component-in-react-router)
- [Navigating (link, navLink, redirect, useNavigate)](#navigating-link-navlink-redirect-usenavigate)
    - [Link \& NavLink:](#link--navlink)
      - [Different way tos use NavLink:](#different-way-tos-use-navlink)
    - [redirect , UseNavigate and `<Navigate>`:](#redirect--usenavigate-and-navigate)
- [error handling in react router:](#error-handling-in-react-router)
- [Different way to load data in react router:](#different-way-to-load-data-in-react-router)
- [Dynamic Routes:](#dynamic-routes)
- [action api and `<Form>`:](#action-api-and-form)
- [Pending UI:](#pending-ui)


# Getting started to React Routing: 

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client';
import './index.css'
import { createBrowserRouter, RouterProvider } from 'react-router';


const router = createBrowserRouter([
  {
    path: '/',
    element: <h1>Welcome to the Home Page</h1>,
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

here,
- createBrowserRouter → Holds all route information (paths, components, elements, children etc).
- RouterProvider → Uses that router array of objects to make the routes work in your React app.

# Nested Routing:

```
src/
├── components/
│   ├── Root.jsx
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Blog/
│   │   ├── BlogLayout.jsx
│   │   ├── AllPosts.jsx
│   │   └── PostDetails.jsx
└── main.jsx
```


```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'

// Import React Router dependencies
import { createBrowserRouter } from 'react-router';
import { RouterProvider } from 'react-router/dom';

// Import components
import Root from './components/Root';
import Home from './components/Home';
import About from './components/About';
import BlogLayout from './components/Blog/BlogLayout';
import AllPosts from './components/Blog/AllPost';



const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    children: [
      {
        path: '/',
        Component: Home
      },
      {
        path: '/about',
        Component: About
      },
      {
        path: '/blog',
        Component: BlogLayout,
        children: [
          {
            index: true,
            Component: AllPosts
          },
        ]
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```


```jsx
// Root.jsx
import { Outlet } from 'react-router';

export default function Root() {
    return (
        <div>
            <h1>My Simple Blog</h1>
            <Outlet /> {/* Nested routes will render here */}
        </div>
    );
}
```


```jsx
// Home.jsx:
export default function Home() {
    return (
        <div>
            <h2>Home Page</h2>
            <p>Welcome to my blog website!</p>
        </div>
    );
}
```


```jsx
// About.jsx:
export default function About() {
    return (
        <div>
            <h2>About Me</h2>
            <p>This is a simple blog site built with React Router.</p>
        </div>
    );
}
```


```jsx
// BlogLayout.jsx
import { Outlet } from 'react-router';

export default function BlogLayout() {
    return (
        <div>
            <h2>Blog Section</h2>
            <Outlet /> {/* Nested routes for blog posts */}
        </div>
    );
}
```


```jsx
// AllPost.jsx:
export default function AllPosts() {
    return (
        <div>
            <h3>All Blog Posts</h3>
            <p>Here is a list of all blog posts.</p>
        </div>
    );
}
```

here, 
- path: '/' → Defines the main route for the entire website.
- children: [...] → Contains nested routes that belong to the parent route.
- path: '/' inside children → Refers to the same route as the parent (/), meaning this child route will render when the user visits the main route (/).
- index: true → Defines a default child route. It renders automatically when the parent route is active — you don’t need to write a manual path for it.
- `<Outlet />` → is a React Router component that acts as a placeholder for rendering nested routes dynamically.
  

### Difference between children props in react &  Outlet component in react router:

- children is a built-in React prop used to pass nested elements directly inside a component.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

export default function App() {
  return (
    <Card>
      <h2>Hello World</h2>
      <p>This is inside the Card component</p>
    </Card>
  );
}
```

- `<Outlet />` is a React Router component that acts as a placeholder for rendering nested routes

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'

// Import React Router dependencies
import { createBrowserRouter } from 'react-router';
import { RouterProvider } from 'react-router/dom';

// Import components
import Root from './components/Root';
import Home from './components/Home';
import About from './components/About';
import BlogLayout from './components/Blog/BlogLayout';
import AllPosts from './components/Blog/AllPost';



const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    children: [
      {
        path: '/',
        Component: Home
      },
      {
        path: '/about',
        Component: About
      },
      {
        path: '/blog',
        Component: BlogLayout,
        children: [
          {
            index: true,
            Component: AllPosts
          },
        ]
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
// Root.jsx
import { Outlet } from 'react-router';

export default function Root() {
    return (
        <div>
            <h1>My Simple Blog</h1>
            <Outlet /> {/* Nested routes will render here */}
        </div>
    );
}
```


# Navigating (link, navLink, redirect, useNavigate)

### Link & NavLink: 

`<Link>` is used to navigate between pages without reloading the browser — unlike a regular `<a>` tag.
It changes the URL client-side and lets React Router render the new route.

`<NavLink>` works just like `<Link>`, but It provides an isActive property so you can style the link differently either using inline css, external css or tailwind css.

```
src/
├── components/
│   ├── Root.jsx
│   ├── Home.jsx
│   ├── About.jsx
│   └── Blogs.jsx
├── index.css
└── main.jsx
```

```jsx
// Root.jsx
import React from 'react';
import { Link, NavLink, Outlet } from 'react-router';

const Root = () => {
    return (
        <div>
            <nav style={{ display: 'flex', gap: '20px', marginBottom: '20px' }}>
                {/* Regular navigation using Link */}
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>

                {/* Navigation with active style using NavLink */}
                <NavLink
                    to="/blogs"
                    style={({ isActive }) => ({
                        color: isActive ? 'orange' : 'black',
                        fontWeight: isActive ? 'bold' : 'normal',
                    })}
                >
                    Blogs
                </NavLink>
            </nav>

            {/* Child routes will appear here */}
            <Outlet />
        </div>
    );
};

export default Root;
```

```jsx
// Root.jsx
import React from 'react';
import { Link, NavLink, Outlet } from 'react-router';

const Root = () => {
    return (
        <div>
            <nav style={{ display: 'flex', gap: '20px', marginBottom: '20px' }}>
                {/* Regular navigation using Link */}
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>

                {/* Navigation with active style using NavLink */}
                <NavLink
                    to="/blogs"
                    style={({ isActive }) => ({
                        color: isActive ? 'orange' : 'black',
                        fontWeight: isActive ? 'bold' : 'normal',
                    })}
                >
                    Blogs
                </NavLink>
            </nav>

            {/* Child routes will appear here */}
            <Outlet />
        </div>
    );
};

export default Root;
```

```jsx
// Home.jsx
import React from 'react';

const Home = () => {
    return (
        <div>
            <h2>Home Page</h2>
            <p>Welcome to my blog website!</p>
        </div>
    );
};

export default Home;
```

```jsx
// About.jsx
import React from 'react';

const About = () => {
    return (
        <div>
            <h2>About Me</h2>
            <p>I'm a passionate web developer sharing my learning journey!</p>
        </div>
    );
};

export default About;
```

```jsx
// Blogs.jsx
import React from 'react';

const Blogs = () => {
    return (
        <div>
            <h2>All Blog Posts</h2>
            <ul>
                <li>Understanding React Hooks</li>
                <li>How React Router Works</li>
                <li>10 Tips to Write Clean Code</li>
            </ul>
        </div>
    );
};

export default Blogs;
```


#### Different way tos use NavLink:

- With Destructuring and inline css:

```jsx
<NavLink
  to="/blogs"
  style={({ isActive }) => ({
    color: isActive ? 'orange' : 'black',
    fontWeight: isActive ? 'bold' : 'normal'
  })}
>
  Blogs
</NavLink>
```

- without destructuring and inline css:

```jsx
<NavLink
  to="/blogs"
  style={(linkInfo) => ({
    color: linkInfo.isActive ? 'orange' : 'black',
    fontWeight: linkInfo.isActive ? 'bold' : 'normal'
  })}
>
  Blogs
</NavLink>
```

- with destructuring and external css:

```jsx
<NavLink
  to="/blogs"
className={({ isActive }) => 
    isActive ? "active" : "in-active"}
>
  Blogs
</NavLink>
```

```css
.active {
  color: orange;
  font-weight: bold;
}

.in-active{
color: black;
font-weight: normal;
}
```

- without a function:

You don't need to write a function, navLink automatically reacive isActive property behind the scens: 

```jsx
<NavLink to="/blogs">
  Blogs
</NavLink>
```

```css
a.active {
  color: orange;
  font-weight: bold;
}

a{
  color: black;
  font-weight: normal;
}
```

- with className: 

```jsx
<NavLink
  to="/blogs"
  className={({ isActive }) =>
            isActive
              ? "text-orange-500 font-bold"
              : "text-black font-normal"
          }
>
  Blogs
</NavLink>
```

### redirect , UseNavigate and `<Navigate>`:

**redirect():** immediately navigates the user to a new route before rendering the component.

It’s typically used :
- when user is not authorized, redirect to /login
- after submitting a form, redirect to another page

**useNavigate():** gives you a function to navigate programmatically after the component has rendered (like using window.location but SPA-friendly).

It's typically used: 
- used with events: button clicks, form submissions, etc.

`<Navigate>` Component: is used inside JSX to declaratively redirect during the component is rendering, often based on state, props, or conditional logic.

It's typically used: 
- Conditional Redirects Based on State or Props


Key Difference: 
- redirect: works before component render
- useNavigate: works after component render
- `<Navigate>`: works during component render


```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client';
import './index.css'

// Import React Router dependencies
import { createBrowserRouter, redirect, RouterProvider } from 'react-router';

// import components
import Root from './Root';
import Home from './Home';
import Login from './Login';
import Dashboard from './Dashboard';
import NavigateExample from './NavigateExample';
import SignUp from './SignUp';


const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page Not Found</h1>,
    children: [
      {
        index: true,
        Component: Home,
      },
      {
        path: 'signup',
        Component: SignUp
      },
      {
        path: 'login',
        Component: Login,
      },
      {
        path: 'dashboard',
        loader: () => {
          const isLoggedIn = localStorage.getItem("loggedIn");

          if (!isLoggedIn) {
            return redirect('/login');
          }
        },
        Component: Dashboard,
      },
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
// Root.jsx
import { Outlet, NavLink, useNavigate } from "react-router";

const Root = () => {
    const navigate = useNavigate();

    const handleBack = () => navigate(-1);   // Go one step back
    const handleForward = () => navigate(1); // Go one step forward

    return (
        <div>
            <nav className="flex justify-center items-center gap-6 py-4 bg-gray-200">
                {/* Back & Forward Buttons */}
                <button
                    onClick={handleBack}
                    className="bg-gray-500 hover:bg-gray-600 text-white px-3 py-1 rounded"
                >
                    ← Back
                </button>

                <button
                    onClick={handleForward}
                    className="bg-gray-500 hover:bg-gray-600 text-white px-3 py-1 rounded"
                >
                    Forward →
                </button>

                {/* Navigation Links */}
                <NavLink
                    to="/"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-bold" : "text-gray-700"
                    }
                >
                    Home
                </NavLink>
                <NavLink
                    to="/login"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-bold" : "text-gray-700"
                    }
                >
                    Login
                </NavLink>
                <NavLink
                    to="/signup"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-bold" : "text-gray-700"
                    }
                >
                    Sign Up
                </NavLink>
                <NavLink
                    to="/dashboard"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-bold" : "text-gray-700"
                    }
                >
                    Dashboard
                </NavLink>
            </nav>

            {/* Nested Routes Render Here */}
            <div className="p-6">
                <Outlet />
            </div>
        </div>
    );
};

export default Root;
```

```jsx
// Home.jsx
import React from 'react';
import { Navigate, useNavigate } from 'react-router';

const Home = () => {

    const navigate = useNavigate();

    const goToLogin = () => {
        navigate("/login");
    }

    return (
        <div className="text-center">
            <h1 className="text-3xl font-semibold mb-4 text-gray-800">
                Welcome to Our App
            </h1>
            <p className="text-gray-600 mb-4">
                Click below to go to the login page.
            </p>
            <button
                onClick={goToLogin}
                className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
            >
                Go to Login
            </button>
        </div>
    );
};

export default Home;
```

```jsx
// Login.jsx
import { useState } from "react";
import { useNavigate } from "react-router";

const Login = () => {

    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [error, setError] = useState("");
    const navigate = useNavigate();

    function handleLogin(e) {
        e.preventDefault();

        // Check if user has signed up first
        const signedUp = localStorage.getItem("signedUp");
        if (!signedUp) {
            setError("You need to sign up first!");
            return;
        }

        // Check credentials
        const savedEmail = localStorage.getItem("userEmail");
        const savedPassword = localStorage.getItem("userPassword");

        if (email === savedEmail && password === savedPassword) {
            localStorage.setItem("loggedIn", "true");
            navigate("/dashboard");
        } else {
            setError("Invalid email or password");
        }
    }

    return (
        <div className="max-w-md mx-auto bg-white shadow-md rounded p-6 mt-10">
            <h2 className="text-2xl font-semibold mb-4 text-center">Login</h2>

            <form onSubmit={handleLogin} className="flex flex-col gap-3">
                <input
                    type="email"
                    placeholder="Email"
                    className="border p-2 rounded"
                    value={email}
                    onChange={(e) => setEmail(e.target.value)}
                    required
                />
                <input
                    type="password"
                    placeholder="password"
                    className="border p-2 rounded"
                    value={password}
                    onChange={(e) => setPassword(e.target.value)}
                    required
                />
                <button
                    type="submit"
                    className="bg-green-500 hover:bg-green-600 text-white py-2 rounded"
                >
                    Login
                </button>
            </form>

            {error && <p className="text-red-500 text-center mt-3">{error}</p>}
        </div>
    );
};

export default Login;
```

```jsx
// SignUp.jsx
import React, { useState } from "react";
import { useNavigate, Navigate } from "react-router";

const SignUp = () => {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [error, setError] = useState("");
    const navigate = useNavigate();

    // Check if user already signed up
    const isSignedUp = localStorage.getItem("signedUp");
    if (isSignedUp) {
        return <Navigate to="/login" />; // Redirect to login if already signed up
    }

    const handleSignUp = (e) => {
        e.preventDefault();

        if (!email || !password) {
            setError("Please fill all fields");
            return;
        }

        // Save user credentials in localStorage (fake authentication)
        localStorage.setItem("signedUp", "true");
        localStorage.setItem("userEmail", email);
        localStorage.setItem("userPassword", password);

        navigate("/login"); // Go to login page after signup
    };

    return (
        <div className="max-w-md mx-auto bg-white shadow-md rounded p-6 mt-10">
            <h2 className="text-2xl font-semibold mb-4 text-center">Sign Up</h2>

            <form onSubmit={handleSignUp} className="flex flex-col gap-3">
                <input
                    type="email"
                    placeholder="Email"
                    className="border p-2 rounded"
                    value={email}
                    onChange={(e) => setEmail(e.target.value)}
                    required
                />
                <input
                    type="password"
                    placeholder="Password"
                    className="border p-2 rounded"
                    value={password}
                    onChange={(e) => setPassword(e.target.value)}
                    required
                />
                <button
                    type="submit"
                    className="bg-green-500 hover:bg-green-600 text-white py-2 rounded"
                >
                    Sign Up
                </button>
            </form>

            {error && <p className="text-red-500 text-center mt-3">{error}</p>}
        </div>
    );
};

export default SignUp;
```

```jsx
// Dashboard.jsx
import React from 'react';
import { useNavigate } from 'react-router';

const Dashboard = () => {
    const navigate = useNavigate();

    console.log(navigate)

    function handleLogout() {
        localStorage.removeItem("loggedIn");
        navigate("/login");
    }

    return (
        <div className="text-center">
            <h1 className="text-3xl font-bold mb-4">Dashboard</h1>
            <p className="text-gray-600 mb-4">
                Welcome, you are logged in successfully!
            </p>
            <button
                onClick={handleLogout}
                className="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded"
            >
                Logout
            </button>
        </div>
    );
};

export default Dashboard;
```

# error handling in react router: 

- errorElement: Handles runtime, loader, and render errors within a specific route and all of its nested child routes. It also catches unmatched paths inside that route branch (if no child route matches and no wildcard route (*) exists). The thrown error can be accessed and displayed using the useRouteError() hook. This hook give you an error object that might include: 

  - status --> 400. 500 etc
  - statusText --> “Not Found”, “Internal Server Error” etc
  - data --> if thrown manually with throw json()
  - message --> regular JavaScript error message


- path: "*": catches all unmatched paths (404) globally, but it Does NOT catch runtime, loader, and render errors — use errorElement for that


```jsx
// main.jsx
import { createBrowserRouter } from "react-router";
import HomePage from "../../pages/HomePage/HomePage";
import MainLayout from "../../layouts/MainLayout/MainLayout";
import ErrorPage from "../../pages/ErrorPage/ErrorPage";
import NotFoundPage from "../../pages/NotFoundPage/NotFoundPage";
import BookDetailsPage from "../../features/books/pages/BookDetailsPage/BookDetailsPage";
import ListedBooksPage from "../../features/books/pages/ListedBooksPage/ListedBooksPage";
import PagesToReadPage from "../../features/books/pages/PagesToReadPage/PagesToReadPage";

export const AppRoutes = createBrowserRouter([
    {
        path: '/',
        Component: MainLayout,
        errorElement: <ErrorPage></ErrorPage>,
        children: [
            {
                index: true,
                Component: HomePage
            },
            {
                path: 'book-details/:id',
                Component: BookDetailsPage
            },
            {
                path: 'listed-books',
                Component: ListedBooksPage,
            },
            {
                path: 'pages-to-read',
                Component: PagesToReadPage,
            },
        ]
    },
    {
        path: "*",
        element: <NotFoundPage></NotFoundPage>
    }
])
```


```jsx
import React from 'react';
import { Link, useRouteError, Navigate } from 'react-router';

const ErrorPage = () => {
    const error = useRouteError();

    if (error.status === 404) {
        // return <NotFoundPage/>; 
        <Navigate to="*" replace>
    }

    console.error(error);
    return (
        <div className="flex flex-col items-center justify-center min-h-screen text-center">
            <h1 className="text-3xl font-bold mb-2">Something went wrong 😢</h1>
            <p className="mb-4 text-gray-600">{error?.status || "Unknown"}</p>
            <p className="mb-4 text-gray-600">{error?.statusText || "No status text"}</p>
            <p className="mb-4 text-gray-600">{error?.message || "No message provided"}</p>
            {error?.data && (
                <p className="mb-4 text-gray-600">{JSON.stringify(error.data)}</p>
            )}
            <Link to="/" className="text-blue-600 underline">
                Go Home
            </Link>
        </div>
    );
};

export default ErrorPage;
```

```jsx
import React from 'react';
import Navbar from '../shared/components/structure/Navbar';
import { Link, useLocation } from 'react-router';

const NotFoundPage = () => {
    const location = useLocation();
    return (
        <div>
            <Navbar></Navbar>
            <div className='min-h-[calc(100vh-105px)] flex flex-col items-center justify-center space-y-4'>
                <h1 className='font-bold text-5xl'>404</h1>
                <p className='text-primary-content/70 text-2xl'>No route matches URL "{location.pathname}"</p>
                <Link to={'/'}><button className='btn btn-primary rounded-full text-white btn-xl'>Home Page</button></Link>
            </div>
        </div>
    );
};

export default NotFoundPage;
```

here, 

Without replace, you’d end up with this behavior:

- User visits /news-details/123dfdaaf
- Error → Redirects to /404
- User presses Back → Goes back to /news-details/123dfdaaf (which errors again 😅)

# Different way to load data in react router: 

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'

// Import React Router dependencies
import { createBrowserRouter } from 'react-router';
import { RouterProvider } from 'react-router/dom';

// Import components
import Root from './components/Root';
import Posts from './components/Posts';



const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page not found</h1>,
    children: [
      {
        path: '/',
        Component: Posts
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
// Root.jsx
import React from 'react';
import { Link, NavLink, Outlet } from 'react-router';

const Root = () => {
    return (
        <div>
            <h1>Different way to load data in react router:</h1>

            {/* Child routes will appear here */}
            <Outlet />
        </div>
    );
};

export default Root;
```


- Method 1: Using useEffect + useState (Classic Way): 
Simple and familiar but Fetch happens after the component render, possible flicker/loading delay

```jsx
// Posts.jsx
import { useEffect, useState } from "react";

const Posts = () => {
    const [posts, setPosts] = useState([]);

    useEffect(() => {
        fetch("https://jsonplaceholder.typicode.com/posts")
            .then((res) => res.json())
            .then((data) => setPosts(data))
            .catch((err) => console.error(err));
    }, []);

    return (
        <div>
            <h2>All Posts (useEffect)</h2>
            {posts.map((post) => (
                <div key={post.id}>
                    <h4>{post.title}</h4>
                    <p>{post.body}</p>
                </div>
            ))}
        </div>
    );
};

export default Posts;
```

- methods 2: Suspense + use:

Suspense works during the component’s initial rendering time. It pauses rendering until the Promise (data fetch) resolves, and shows a fallback (like a loading spinner) during that time.


```jsx
// main.jsx
import { StrictMode, Suspense } from 'react'
import { createRoot } from 'react-dom/client'

// Import React Router dependencies
import { createBrowserRouter } from 'react-router';
import { RouterProvider } from 'react-router/dom';

// Import components
import Root from './components/Root';
import Home from './components/Home';
import Posts from './components/Posts';


const postPromise = fetch("https://jsonplaceholder.typicode.com/posts")
  .then(res => res.json())

const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page not found</h1>,
    children: [
      {
        path: '/',
        element: <Suspense fallback={<h1>Loading...........</h1>}>
          <Posts postPromise={postPromise}></Posts>
        </Suspense>
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
import { use } from "react";

const Posts = ({ postPromise }) => {
    const posts = use(postPromise)

    return (
        <div>
            <h2>All Posts (loader)</h2>
            {posts.slice(0, 5).map((post) => (
                <div key={post.id}>
                    <h4>{post.title}</h4>
                    <p>{post.body}</p>
                </div>
            ))}
        </div>
    );
};

export default Posts;
```

- Method 3: Using loader and useLoaderData:

React Router’s loader API lets you load data before rendering a route. This means your UI can render immediately with the fetched data — no extra loading flicker.

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'

// Import React Router dependencies
import { createBrowserRouter } from 'react-router';
import { RouterProvider } from 'react-router/dom';

// Import components
import Root from './components/Root';
import Home from './components/Home';
import Posts from './components/Posts';



const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page not found</h1>,
    children: [
      {
        path: '/',
        loader: () => fetch("https://jsonplaceholder.typicode.com/posts"),
        hydrateFallbackElement: <p>Loading posts...</p>,
        Component: Posts
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
import { useLoaderData } from "react-router";

const Posts = () => {
    const posts = useLoaderData(); // Access loader data inside components

    return (
        <div>
            <h2>All Posts (loader)</h2>
            {posts.slice(0, 5).map((post) => (
                <div key={post.id}>
                    <h4>{post.title}</h4>
                    <p>{post.body}</p>
                </div>
            ))}
        </div>
    );
};

export default Posts;
```

So in short:

- useEffect → fetches data after render.
- Suspense + use() → fetches data during render.
- loader + useLoaderData → fetches data before render.

# Dynamic Routes:

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client';
import './index.css'

// Import React Router dependencies
import { createBrowserRouter, RouterProvider } from 'react-router';

// import components
import Root from './Root';
import Home from './Home';
import Users from './Users';
import UserDetails from './UserDetails';


const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page Not Found</h1>,
    children: [
      {
        index: true,
        // path: '/',
        Component: Home,
      },
      {
        path: 'users',
        Component: Users,
        loader: () => fetch("https://jsonplaceholder.typicode.com/users"),
        hydrateFallbackElement: <h1>Loading............</h1>
      },
      {
        path: 'users/:id',
        Component: UserDetails,
        loader: ({ params }) => fetch(`https://jsonplaceholder.typicode.com/users/${params.id}`),
        hydrateFallbackElement: <h1>Loading............</h1>
      }
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
import React from 'react';
import { NavLink, Outlet } from 'react-router';

const Root = () => {
    return (
        <div className="min-h-screen bg-gray-50">
            <nav className="flex gap-6 bg-white shadow p-4">
                <NavLink
                    to="/"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-semibold" : "text-gray-700"
                    }
                >
                    Home
                </NavLink>
                <NavLink
                    to="/users"
                    className={({ isActive }) =>
                        isActive ? "text-blue-600 font-semibold" : "text-gray-700"
                    }
                >
                    Users
                </NavLink>
            </nav>

            <main className="p-6 max-w-4xl mx-auto">
                <Outlet /> {/* renders child routes */}
            </main>
        </div>
    );
};

export default Root;
```

```jsx
// pages/Home.jsx
const Home = () => {
    return (
        <div className="text-center">
            <h1 className="text-3xl font-bold text-blue-600 mb-4">Welcome!</h1>
            <p className="text-gray-600">
                Explore dynamic routing with React Router v7.
            </p>
        </div>
    );
};

export default Home;
```

```jsx
// pages/Users.jsx
import { useLoaderData, Link } from "react-router";

const Users = () => {
    const users = useLoaderData();

    return (
        <div>
            <h2 className="text-2xl font-bold mb-4 text-gray-800">
                User List
            </h2>
            <ul className="grid gap-4">
                {users.map((user) => (
                    <li
                        key={user.id}
                        className="bg-white p-4 shadow rounded-lg hover:shadow-md transition"
                    >
                        <h3 className="font-semibold text-lg">{user.name}</h3>
                        <p className="text-gray-500">{user.email}</p>
                        <Link
                            to={`/users/${user.id}`}
                            // to={`${user.id}`}

                            className="text-blue-500 hover:underline"
                        >
                            View Details
                        </Link>
                    </li>
                ))}
            </ul>
        </div>
    );
};

export default Users;
```

```jsx
// pages/UserDetails.jsx
import { useParams, useLoaderData, Link } from "react-router";

const UserDetails = () => {
    const { id } = useParams();
    const user = useLoaderData();

    return (
        <div className="bg-white p-6 rounded-lg shadow">
            <h2 className="text-2xl font-bold text-gray-800 mb-4">
                User Details (ID: {id})
            </h2>
            <p><strong>Name:</strong> {user.name}</p>
            <p><strong>Email:</strong> {user.email}</p>
            <p><strong>Phone:</strong> {user.phone}</p>
            <p><strong>Website:</strong> {user.website}</p>

            <Link
                to="/users"
                className="inline-block mt-4 text-blue-500 hover:underline"
            >
                Back to Users
            </Link>
        </div>
    );
};

export default UserDetails;
```

here, 

- ({ params }) => fetch(...): When you define a dynamic route like /users/:DynamicRoute, React Router automatically provides that dynamic part inside an object called params, which it extracts from the URL.

Inside the function parameter, React Router passes a single argument — an object that looks like this:

```jsx
      {
        path: 'users/:id',
        Component: UserDetails,
        loader: (params) => { 
          console.log(params) // {request: Request, params: {…}, context: RouterContextProvider}
          return fetch(`https://jsonplaceholder.typicode.com/users/${params.id}`)
        },
        hydrateFallbackElement: <h1>Loading............</h1>
      }
```

so if we destructure only params, we get the actual dynamic values directly:

```jsx
      {
        path: 'users/:id',
        Component: UserDetails,
        loader: ({params}) => { 
          console.log(params) // {id: '1'}
          return fetch(`https://jsonplaceholder.typicode.com/users/${params.id}`)
        },
        hydrateFallbackElement: <h1>Loading............</h1>
      }
```

- useParams(): Is a React Router hook that lets you read the dynamic part of the URL directly from the browser’s address bar.



# action api and `<Form>`: 
In React Router Data API, the action function with `<Form>` component handles form submissions (like POST, PUT, DELETE). When you use `<Form method="post">`, React Router automatically sends the form data to the route’s action function, where you can access it using `await request.formData()`.

```jsx
// main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client';
import './index.css'

// Import React Router dependencies
import { createBrowserRouter, RouterProvider } from 'react-router';

// import components
import Root from './Root';
import Home from './Home';
import AddUserAction from './AddUserAction';
import AddUserManual from './AddUserManual';
import action from './action';


const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page Not Found</h1>,
    children: [
      {
        index: true,
        Component: Home,
      },
      {
        path: "add-user-action",
        action: action,
        Component: AddUserAction,
      },
      {
        path: "add-user-manual",
        Component: AddUserManual,
      },
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
// Root.jsx
import { Outlet, Link } from "react-router";

const Root = () => {
    return (
        <div className="p-6">
            <h1 className="text-2xl font-bold text-center mb-4">User Management</h1>

            <nav className="flex justify-center gap-4 mb-6">
                <Link className="text-blue-600 hover:underline" to="/">Home</Link>
                <Link className="text-blue-600 hover:underline" to="/add-user-action">
                    Add User (Action)
                </Link>
                <Link className="text-blue-600 hover:underline" to="/add-user-manual">
                    Add User (Manual)
                </Link>
            </nav>

            <Outlet />
        </div>
    );
};

export default Root;
```

```jsx
// Home.jsx
import { useEffect, useState } from "react";


const Home = () => {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        const saved = JSON.parse(localStorage.getItem("users")) || [];
        setUsers(saved);
    }, []);

    return (
        <div className="max-w-md mx-auto">
            <h2 className="text-xl font-semibold mb-3">All Users</h2>

            {users.length === 0 ? (
                <p>No users found. Add one!</p>
            ) : (
                <ul className="space-y-2">
                    {users.map((u, i) => (
                        <li key={i} className="border p-3 rounded">
                            <p><strong>Name:</strong> {u.name}</p>
                            <p><strong>Email:</strong> {u.email}</p>
                        </li>
                    ))}
                </ul>
            )}
        </div>
    );
};

export default Home;
```

```js
// action.js
import { redirect } from "react-router";

const action = async ({ request }) => {

    const formData = await request.formData();

    console.log(request) // Request {method: 'POST', url: 'http://localhost:5173/add-user-action', headers: Headers, destination: '', referrer: 'about:client', …}
    console.log(formData) // FormData {}
    console.log("name", formData.get("name")) // name: Angela Sanchez

    const newUser = {
        name: formData.get("name"),
        email: formData.get("email"),
    };

    // Save to localStorage
    const existing = JSON.parse(localStorage.getItem("users")) || [];
    existing.push(newUser);
    localStorage.setItem("users", JSON.stringify(existing));

    // Redirect to home
    // return redirect("/");
    return newUser
}

export default action;
```

Note: action function MUST be declared as `async` and use `await request.formData()` because:
- The `request.formData()` method returns a Promise (it takes time to read the form data from the HTTP request).
- If you don’t use `await`, `formData` will be a pending Promise — not the actual form values.
- As a result, `formData.get("name")` and `formData.get("email")` would fail or return `undefined`.


```jsx
// AddUserAction.jsx
import React from 'react';
import { Form, useActionData } from 'react-router';

const AddUserAction = () => {

    const data = useActionData() // Access returned data from action()
    console.log(data)

    return (
        <div className="max-w-md mx-auto">
            <h2 className="text-xl font-semibold mb-4">Add User (Using Action)</h2>

            {/* ✅ This Form automatically calls the `action` in the router */}
            <Form method="post" className="space-y-4">
                <div>
                    <label className="block mb-1 font-medium">Name:</label>
                    <input
                        type="text"
                        name="name"
                        required
                        className="border p-2 w-full rounded"
                    />
                </div>

                <div>
                    <label className="block mb-1 font-medium">Email:</label>
                    <input
                        type="email"
                        name="email"
                        required
                        className="border p-2 w-full rounded"
                    />
                </div>

                <button
                    type="submit"
                    className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
                >
                    Submit
                </button>
            </Form>

            {/* ✅ Show result using useActionData */}
            {data && (
                <div className="mt-4 p-3 border rounded bg-green-50">
                    <p className="font-semibold text-green-700">✅ User Added Successfully!</p>
                    <p><strong>Name:</strong> {data.name}</p>
                    <p><strong>Email:</strong> {data.email}</p>
                </div>
            )}
        </div>
    );
};

export default AddUserAction;
```

```jsx
// addUserManual.jsx
import { useState } from "react";
import { useNavigate } from "react-router";


const AddUserManual = () => {

    const navigate = useNavigate();
    const [name, setName] = useState("");
    const [email, setEmail] = useState("");

    function handleSubmit(e) {
        e.preventDefault();

        const newUser = { name, email };
        const existing = JSON.parse(localStorage.getItem("users")) || [];
        existing.push(newUser);
        localStorage.setItem("users", JSON.stringify(existing));

        navigate("/"); // manually redirect
    }

    return (
        <div className="max-w-md mx-auto">
            <h2 className="text-xl font-semibold mb-4">Add User (Manual Submit)</h2>

            {/* 🧠 Normal form */}
            <form onSubmit={handleSubmit} className="space-y-4">
                <div>
                    <label className="block mb-1 font-medium">Name:</label>
                    <input
                        type="text"
                        value={name}
                        onChange={(e) => setName(e.target.value)}
                        required
                        className="border p-2 w-full rounded"
                    />
                </div>

                <div>
                    <label className="block mb-1 font-medium">Email:</label>
                    <input
                        type="email"
                        value={email}
                        onChange={(e) => setEmail(e.target.value)}
                        required
                        className="border p-2 w-full rounded"
                    />
                </div>

                <button
                    type="submit"
                    className="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700"
                >
                    Submit
                </button>
            </form>
        </div>
    );
};

export default AddUserManual;
```

# Pending UI:
we can show loading states in 5 ways:
- useNavigation()
- `<NavLink>` with isPending
- HydraFallbackElement
- Suspense
- useState 

```jsx
// main.jsx
import { StrictMode, Suspense } from 'react'
import { createRoot } from 'react-dom/client';
import './index.css'

import { createBrowserRouter, RouterProvider } from 'react-router';
import Root from './Root';
import Home from './Home';
import Users from './Users';
import Posts from './Posts';
import UserDetails from './UserDetails';

// fetchData for Suspense outside router
export const fetchData = fetch("https://jsonplaceholder.typicode.com/posts").then(res => res.json())

const router = createBrowserRouter([
  {
    path: '/',
    Component: Root,
    errorElement: <h1>Page Not Found</h1>,
    children: [
      { index: true, Component: Home },
      {
        path: 'users',
        Component: Users,
        loader: () => fetch("https://jsonplaceholder.typicode.com/users"),
        hydrateFallbackElement: <div className="flex justify-center">
          <span className="loading loading-spinner size-40"></span>
        </div>
      },
      {
        path: 'users/:id',
        Component: UserDetails
      },
      {
        path: 'posts',
        element: (
          <Suspense fallback={<div className="flex justify-center">
            <span className="loading loading-dots size-40"></span>
          </div>}>
            <Posts fetchData={fetchData} />
          </Suspense>
        )
      },
    ]
  },
])

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <RouterProvider router={router}></RouterProvider>
  </StrictMode>,
)
```

```jsx
// Root.jsx
import React from "react";
import { NavLink, Outlet, useNavigation } from "react-router";

const Root = () => {
    // 🌀 Detect global navigation state
    const navigation = useNavigation();

    // It can be: "idle" | "submitting" | "loading"
    // const isGlobalLoading = navigation.state === "loading";
    const isGlobalLoading = Boolean(navigation.location);


    return (
        <div className="min-h-screen bg-gray-50 relative">
            {/* 🔵 Global Loading Spinner (top bar overlay) */}
            {isGlobalLoading && (
                <div className="flex justify-center">
                    <span className="loading loading-ring size-40"></span>
                </div>
            )}

            {/* 🧭 Navigation Bar */}
            <nav className="flex justify-center gap-6 bg-white shadow p-4 mt-12">
                {/* Home Link */}
                <NavLink to="/">
                    {({ isActive, isPending }) => (
                        <span
                            className={`
                flex items-center gap-2 px-3 py-2 rounded transition
                ${isActive ? "text-blue-600 font-semibold" : "text-gray-700"}
                ${isPending ? "text-yellow-500" : ""}
              `}
                        >
                            {isPending && (
                                <span className="loading loading-spinner loading-sm"></span>
                            )}
                            {isPending ? "Loading..." : "Home"}
                        </span>
                    )}
                </NavLink>

                {/* Users Link */}
                <NavLink to="/users">
                    {({ isActive, isPending }) => (
                        <span
                            className={`
                flex items-center gap-2 px-3 py-2 rounded transition
                ${isActive ? "text-blue-600 font-semibold" : "text-gray-700"}
                ${isPending ? "text-yellow-500" : ""}
              `}
                        >
                            {isPending && (
                                <span className="loading loading-spinner loading-sm"></span>
                            )}
                            {isPending ? "Loading..." : "Users"}
                        </span>
                    )}
                </NavLink>

                {/* Posts Link */}
                <NavLink to="/posts">
                    {({ isActive, isPending }) => (
                        <span
                            className={`
                flex items-center gap-2 px-3 py-2 rounded transition
                ${isActive ? "text-blue-600 font-semibold" : "text-gray-700"}
                ${isPending ? "text-yellow-500" : ""}
              `}
                        >
                            {isPending && (
                                <span className="loading loading-spinner loading-sm"></span>
                            )}
                            {isPending ? "Loading..." : "Posts"}
                        </span>
                    )}
                </NavLink>
            </nav>

            {/* 🧩 Child Routes */}
            <main className="p-6 max-w-4xl mx-auto">
                <Outlet />
            </main>
        </div>
    );
};

export default Root;
```

```jsx
// Home.jsx
import React from 'react';

const Home = () => {
    return (
        <div className="text-center">
            <h1 className="text-3xl font-bold text-blue-600 mb-4">Welcome!</h1>
            <p className="text-gray-600">
                Explore pending ui.
            </p>
        </div>
    );
};

export default Home;
```

```jsx
// Users.jsx
import { useLoaderData, Link } from "react-router";

const Users = () => {
    const users = useLoaderData();

    return (
        <div>
            <h2 className="text-2xl font-bold mb-4 text-gray-800">
                User List
            </h2>
            <ul className="grid gap-4">
                {users.map((user) => (
                    <li
                        key={user.id}
                        className="bg-white p-4 shadow rounded-lg hover:shadow-md transition"
                    >
                        <h3 className="font-semibold text-lg">{user.name}</h3>
                        <p className="text-gray-500">{user.email}</p>
                        <Link
                            to={`/users/${user.id}`}
                            // to={`${user.id}`}

                            className="text-blue-500 hover:underline"
                        >
                            View Details
                        </Link>
                    </li>
                ))}
            </ul>
        </div>
    );
};

export default Users;
```

```jsx
// UserDetails.jsx
import { useEffect, useState } from "react";
import { Link, useParams } from "react-router";

const UserDetails = () => {
    const { id } = useParams();
    const [user, setUser] = useState({})
    const [loading, setLoading] = useState(true)

    useEffect(() => {
        fetch(`https://jsonplaceholder.typicode.com/users/${id}`)
            .then(res => res.json())
            .then(data => setUser(data))
            .finally(() => setLoading(false))
    }, [id])

    if (loading) {
        return <div className="flex justify-center">
            <span className="loading loading-infinity size-40"></span>
        </div>
    }
    return (
        <div className="bg-white p-6 rounded-lg shadow">
            <h2 className="text-2xl font-bold text-gray-800 mb-4">
                User Details (ID: {id})
            </h2>
            <p><strong>Name:</strong> {user.name}</p>
            <p><strong>Email:</strong> {user.email}</p>
            <p><strong>Phone:</strong> {user.phone}</p>
            <p><strong>Website:</strong> {user.website}</p>

            <Link
                to="/users"
                className="inline-block mt-4 text-blue-500 hover:underline"
            >
                Back to Users
            </Link>
        </div>
    );
};

export default UserDetails;
```

```jsx
// Post.jsx
import React, { use } from 'react';

const Posts = ({ fetchData }) => {
    const posts = use(fetchData)
    console.log(posts)
    return (
        <div className="p-4">
            <h2 className="text-2xl font-semibold mb-4">Posts (Suspense Example)</h2>
            <ul className="space-y-2">
                {posts.slice(0, 50).map(post => (
                    <li key={post.id} className="p-3 border rounded hover:bg-gray-50 transition">
                        {post.title}
                    </li>
                ))}
            </ul>
        </div>
    );
};

export default Posts;
```

