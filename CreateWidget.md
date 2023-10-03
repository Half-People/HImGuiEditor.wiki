# CreateWidget
You can go to [Object/DefaultWidget.h](https://github.com/Half-People/HImGuiEditor/blob/main/HalfPeopleStudioImGuiEditor/DefaultWidget.h) in the main project to see more examples :)

1.create your WidgetClass
```cpp
/*Your Widget Calss Name*/
class MyWidget :public HWidget
{
public:
	MyWidget/*Your Widget Calss Name*/()
	{
	}

	virtual void DrawIconForControlPanel()override
	{
		return;
	}
	virtual std::string Export(std::string Offset) override
	{
	}
	virtual void Draw()override
	{
	}
	virtual void DetailPanelWidget()override
	{
                //The details panel draws content when this Widget is selected
		return;
	}
	virtual HWidget* CreateSelfClass()override { /*Return self class e.g. return new MyWidget();*/ }

	virtual json Copy()override {
		json J;
		PreCopy(J);
                // Save all variables used by Widget       e.g. J["Index"] = index;
		return J;
	}
	virtual void Paste(json Data)override {
		PrePaste(Data);
                // Load all variables Save used by Widget  e.g. index = Data["Index"]; 
		return;
	}
private:
//What variables this Widget needs to input or use can be added here.    e.g. int index = 0;
};
```

2.Add basic information
```cpp
//Required  Since the project contains a translation function, it needs to have two Widget names.
static std::string MyWidget = "MyWidget";
static std::string MyWidgetID = "MyWidget";
//Optional
static std::vector<std::string> MyWidgetInculd = {
    .../*.h file*/
}
static std::vector<std::string> MyWidgetRequestCompileFile = {
    .../*.cpp file*/
}

class MyWidget :public HWidget
{
    MyWidget()
    {


    }
```