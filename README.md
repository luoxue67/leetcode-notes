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

#题643 滑动窗口类型的题目
 虽然可以暴力求解 一个个算出来 但只适合小数据 节省运算时间 应运用滑动窗口
 double findMaxAverage(vector<int>& nums, int k) {
        int n = nums.size();
        double sum = 0;
        for(int i = 0; i < k; i++){
            sum += nums[i];
        }
        double maxSum = sum;
        for(int i = k; i < n; i++){
            sum = sum - nums[i - k] + nums[i];
            if(sum > maxSum){
                maxSum = sum;
            }
        }
        return maxSum / k;
    }
#题三 
    移动窗口的解题思路
    int lengthOfLongestSubstring(string s) {
        std::string str0;  #字符串初始化
        int max=0;
        int maxSum=0;
        for(int i=0;i<s.size();++i){
            if(str0.find(s[i])==string::npos){  #寻找子串在字符串中的位置 找到返回未找到返回string::npos
                str0.append(1,s[i]);            #在末尾添加字符  s.push_back('!');  直接进行加等也可以 
            }
            else{
                if(str0.size()>max) {
                    max=str0.size();
                }
                str0=str0.substr(str0.find(s[i])+1); 截断到重复字符的下一位
                str0.append(1,s[i]);
            }
        }
        if(str0.size()>max) {
                    max=str0.size();
                }
        return max;

题56 合并区间
    #解题过程中出现的问题是运用for循环 如果上次循环中删除了一个元素 i++ 会导致上个数列没有再次与下个数列进行比较 跳过了一个数列 所以这题目要运用while循环
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());  #排序 从数组intervals的begin 到结束直接排序
        int i = 0;
        while(i < (int)intervals.size()-1)
        {
            if(intervals[i][1] >= intervals[i+1][0])
            {
                intervals[i][1] = max(intervals[i][1], intervals[i+1][1]);
                intervals.erase(intervals.begin()+i+1);  #删除序号i+1的元素
            }
            else
            {
                i++;
            }
        }
        return intervals;
    }
};

    #这里的另一个思路 是开辟新的动态数组 性能会更优一点
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        vector<vector<int>> res;
        if(intervals.empty()) return res;
        sort(intervals.begin(), intervals.end());

        res.push_back(intervals[0]);    #(将intervals的第零个元素拷贝到res中)
        for(int i = 1; i < intervals.size(); i++)
        {
            auto& last = res.back();    #提取res的最后一个元素
            if(last[1] >= intervals[i][0])
            {
                last[1] = max(last[1], intervals[i][1]);
            }
            else
            {
                res.push_back(intervals[i]);
            }
        }
        return res;
    }
};

函数	                功能
push_back(x)	    尾部添加元素 x
pop_back()	        删除尾部元素，无返回
back()          	获取尾部元素引用
front()	            获取头部元素引用
insert(pos,x)	    pos 位置插入 x
erase(pos)	        删除 pos 处元素
size()	            元素数量
empty()	            判断是否为空
clear()	            清空所有元素
emplace_back(...)	尾部原地构造，替代 push_back，性能更好