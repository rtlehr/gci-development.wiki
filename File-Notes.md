**Change Site Title**

AppLogo.vue

**Change CSS**

app.css

**Add Sidebar menu items**

AppSidebar.vue

```
const mainNavItems: NavItem[] = [
    {
        title: 'Dashboard',
        href: dashboard(),
        icon: LayoutGrid,
    },
];
```

**Add Icon to menu item**

AppSidebar.vue

https://lucide.dev/icons/

```

import { BookOpen, FolderGit2, LayoutGrid } from 'lucide-vue-next';

```
