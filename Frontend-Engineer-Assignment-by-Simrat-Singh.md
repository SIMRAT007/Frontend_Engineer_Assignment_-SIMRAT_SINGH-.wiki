**# Frontend Engineer Assignment**

***

Github Link - https://github.com/SIMRAT007/Steeleye_Frontend_Assignment



***


• Based on the code below answer the following queries:




**## 1. Explain what the simple List component does.**

- List is used to store multiple items of the same and different datatype under a variable. It is basically an array. We can perform various operations on it such as map() to loop over the list/array to list down all the elements. WrappedListComponent creates an unordered list. It takes an array (items) of strings(text) as props. For each item in the array, it maps through all and displays their content on the screen with a background color of 'Red'. If one item is selected, then it displays it with a different background color (Green). The user can click on an item and it will get selected and will get background color of Green.

![image](https://user-images.githubusercontent.com/54469728/193467518-cc47819b-61c0-44b9-b7ca-f9e03415391c.png)

*The wrappedListComponent returns a memoized components list. By memoized it states that it doesn't re-render unnecessarily that is if the component's props don't change it doesn't re-render.


***




**## 2. What problems / warnings are there with code?**

* useState variables being misplaced.
[selectedIndex, setSelectedIndex] = useState();  // Correction
 
![image](https://user-images.githubusercontent.com/54469728/193467577-368b9be3-3ee9-4d0f-b7d6-36dcddbe0761.png)

* Array should be arrayOf as we are defining type of array elements as well. shapeOf should be shape(syntax error).

![image](https://user-images.githubusercontent.com/54469728/193467599-08ece97d-78b0-455d-8704-f53c25902fed.png)

* The isSelected prop expects a boolean value. I was able to catch this semantic error through propTypes defined for the SingleListItem component. Here is one possible solution: isSelected={selectedIndex === index}.

![image](https://user-images.githubusercontent.com/54469728/193467624-f05ee9f7-e26d-404c-a6b8-9c8119779dfd.png)

* Defining a default prop as null is not recommended.
![image](https://user-images.githubusercontent.com/54469728/193467645-1b507387-199f-4bce-82cc-f5e2419ca38a.png)


> Correction :

items: [ { text: "Simrat", index: 1 }, { text: "Simrat Singh", index: 1 }, { text: "Simrat11911810", index: 1 } ] };



* OnClickHandler is basically being called as a function here which is why rendered color is always green as it takes value of index initially passed always, instead it should be called as a arrow function.
![image](https://user-images.githubusercontent.com/54469728/193467666-67cf8740-054a-4ee8-9c7d-1d397f3fd595.png)

> Correction :

onClick={()=>onClickHandler(index)}



***



**## 3. Please fix, optimize, and/or modify the component as much as you think is necessary.**


I applied two approaches

* 1st When clicked on list, the color of whole list will change.
* 2nd when clicked on particular item of list, it will change the particular number item color.


* 1st -

Code Link - https://github.com/SIMRAT007/Steeleye_Frontend_Assignment

![image](https://user-images.githubusercontent.com/54469728/193467944-92276b64-4a0f-4528-b969-7cf72d1f19e4.png)

![image](https://user-images.githubusercontent.com/54469728/193468191-f812a103-c6db-4c4d-8684-64f1481626d9.png)


Before Clicked –
![image](https://user-images.githubusercontent.com/54469728/193467997-f7c5f777-1637-4630-8c14-d1133f9a7548.png)

After Clicked -
![image](https://user-images.githubusercontent.com/54469728/193468008-9562bfbd-2412-4150-a07e-d6cc6f86b67a.png)


* 2nd -

2nd code - https://codesandbox.io/s/steeleye-tryifz?file=/src/App.js

Before Clicked –
 
![image](https://user-images.githubusercontent.com/54469728/193468062-8180ced2-fd31-4aff-a96f-13b9fe13de5a.png)


After Clicked –

![image](https://user-images.githubusercontent.com/54469728/193468069-2f4a82bf-0c3a-48ff-b501-8b6fde194198.png)


## **_PDF LINK OF WHOLE DOCUMENT BELOW_**

[DRIVE LINK](https://drive.google.com/file/d/19ONpwlCKjyM4pVgwzddC_Lm89L3joJfT/view?usp=sharing)




