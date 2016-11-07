
# avoid getfield opcode
避免getfield操作，操作全局变量时Java虚拟机会多次使用getfield操作，转换成局部变量可以减少getfield操作，提高性能。（参考http://blog.csdn.net/gaopu12345/article/details/52084218 ）

`````````
    public String replace(char oldChar, char newChar) {
        if (oldChar != newChar) {
            int len = value.length;
            int i = -1;
            char[] val = value; /* avoid getfield opcode */

            while (++i < len) {
                if (val[i] == oldChar) {
                    break;
                }
            }
            if (i < len) {
                char buf[] = new char[len];
                for (int j = 0; j < i; j++) {
                    buf[j] = val[j];
                }
                while (i < len) {
                    char c = val[i];
                    buf[i] = (c == oldChar) ? newChar : c;
                    i++;
                }
                return new String(buf, true);
            }
        }
        return this;
    }
`````````
