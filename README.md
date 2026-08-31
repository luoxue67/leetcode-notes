# leetcode-notes
力扣刷题代码与笔记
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