Welcome to the algorithm wiki!
```
public static void sort(List<Fortress> list) {
        list.sort(((o1, o2) -> o2.radius - o1.radius));
    }

    public static void findPath(List<Fortress> fortressList) {
        Fortress root = fortressList.get(0);
        fortressList.remove(0);

        for (int i = 0 ; i < fortressList.size(); i++) {
            root.addChild(fortressList.get(i));
        }

        int level = getLevel(root);
        System.out.println(level);
    }
}
```