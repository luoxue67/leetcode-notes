# leetcode-notes
力扣刷题代码与笔记（要先构思在进行编写）
2026.8.31 星期一
#题27 移除元素
    int removeElement(vector<int>& nums, int val) {
        int k=0;
        for(int i=0;i<nums.size();++i)
        {
            if(nums[i]!=val)
            {
                nums[k]=nums[i];
                k++;
            }
        }
        return k;
    }
#如果只是读取数组、不修改，写 `const vector<int>& nums`，防止误修改
#`vector<int> nums`：会复制一份新数组，函数改的是副本，外面原数组不变
#接收外部的整数动态数组，函数内修改就是改原来的数组，实现原地修改

#题283 移动零
#解题思路与题27一致
    void moveZeroes(vector<int>& nums) {
        int k=0;
        for(int i=0;i<nums.size();i++)
        {
            if(nums[i]!=0){
                nums[k]=nums[i];
                k++;
            }
        }
        for(;k<nums.size();k++)
        {
            nums[k]=0;
        }
#关于数组的处理问题

#题125
#头函数<cctype>	作用
    isalpha(c)	是否为字母（a‑z,A‑Z）
    isdigit(c)	是否为数字 (0‑9)
    islower(c)	是否小写字母 a‑z
    isupper(c)	是否大写字母 A‑Z
    isalnum(c)	是否字母或数字
    isspace(c)	是否空白字符 (空格、换行、tab)
    tolower(c)	转小写
    toupper(c)	转大写
    isalnum(int c)	是否字母或者数字
    isalpha(int c)	是否字母（a‑z A‑Z）
#该题目注意事项  ASCLL的范围值32-126 所以本题并不考虑负数的问题 而cctype只能处理正数 所以使用的的时候要isalnum(static_cast<unsigned char>(c) static_cast将c强制转化成unsigned char

#本题目.length()和.size()完全等价

#题167
    双指针 偏大tail左移 偏小head右移直到符合target 最后如果没找到返回空值
    vector<int>的返回即为return {head+1,tail+1}

#题28
    双指针一个个判断是否相等 唯一需要注意的是若判断到一半不相等 要返回最开始判断重新进行判断

#题26 做题目要严谨一点 判断返回值是否符合要求 这题目就是双指针进行数组内元素替代
