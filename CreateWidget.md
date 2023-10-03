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
static std::string MyWidgetName = "MyWidget";
static std::string MyWidgetID = "MyWidget";
//Optional
//Can be used alone
static std::string MyWidgetInculdPath = "/*Need to use local path*/";
//Can be used alone
static std::string MyWidgetLibPath = "/*Need to use local path*/";
//Can be used alone
static std::vector<std::string> MyWidgetInculd = {
    .../*.h file*/
};
//Can be used alone
static std::vector<std::string> MyWidgetRequestCompileFile = {
    .../*.cpp file*/
};
//Need to cooperate MyWidgetInculd for use
static std::string MyWidgetLib = 
"... /*single lib : e.g. #pragma comment(lib,"Test.lib")     multiple lib : #pragma comment(lib,"Test.lib") \n #pragma comment(lib,"Test1.lib") */";
//Can be used alone
//Some small Widgets that can be implemented with just one function can add the function here
static std::string MyWidgetFunction = R("
...
//e.g. namespace HEditor {
//    void DrawHButton(){
//        ImGui::Button("Hello Wrold");
//        ImGui::Text("(●'◡'●)");
//    }
//}
");
class MyWidget :public HWidget
{
    MyWidget()
    {
        //Required
        WidgetName = &MyWidgetName;
        WidgetNameID = &MyWidgetID;
        // Modify available movement methods
        HArrowFlag = HArrow_SizeFlag_Default; //e.g. HArrow_SizeFlag_NotResize  HArrow_SizeFlag_OnlyX  HArrow_SizeFlag_Default
        //Optional  Configure according to the variables you configured above
        Inculd = &MyWidgetInculd ;
        RequestCompileFile = &MyWidgetRequestCompileFile ;
        Lib = &MyWidgetLib ;
        Function = &MyWidgetFunction ;
        LibPath = &MyWidgetLibPath ;
        InculdPath = &MyWidgetInculdPath ;
    }
```

3.Add Widget icon
```cpp
	virtual void DrawIconForControlPanel()override
	{
                //The icon does not need to be interactive, so if it needs a value, you can create a variable here
                //e.g. int DemoInt = 0;
                //ImGui::DragInt("DragInt",&DemoInt);
		return;
	}
```
4.Create own class
```cpp
virtual HWidget* CreateSelfClass()override { return new MyWidget()/*return new Your Class();*/; }
```
5.Define required variables
```cpp
class MyWidget :public HWidget
{
   ...
private:
	char Title[200] = { "DragInt" };
	Int DragBuffer;
	float Speed = 1;
	int Mmin = 0;
	int Mmax = 10;
	char Mformat[200] = { "% .3f" };
	ImGuiSliderFlags Mflage;
};

```
6.Drawing details panel editable content
```cpp
	virtual void DetailPanelWidget()override
	{

		ImGui::InputText("Title", Title, sizeof(Title));
		ImGui::DragFloat("Speed", &Speed, 0.1, 0.01, 100000);
		ImGui::DragInt("min", &Mmin, 0.1, -100000);
		ImGui::DragFloat("max", &Mmax, 0.1, 0, 100000);
		ImGui::InputText("format", Mformat, sizeof(Mformat));

		if (ImGui::TreeNode("Flags"))
		{
			ImGui::CheckboxFlags("ImGuiSliderFlags_None           ", &Mflage, ImGuiSliderFlags_None);
			ImGui::CheckboxFlags("ImGuiSliderFlags_AlwaysClamp    ", &Mflage, ImGuiSliderFlags_AlwaysClamp);
			ImGui::CheckboxFlags("ImGuiSliderFlags_Logarithmic    ", &Mflage, ImGuiSliderFlags_Logarithmic);
			ImGui::CheckboxFlags("ImGuiSliderFlags_NoRoundToFormat", &Mflage, ImGuiSliderFlags_NoRoundToFormat);
			ImGui::CheckboxFlags("ImGuiSliderFlags_NoInput        ", &Mflage, ImGuiSliderFlags_NoInput);
			ImGui::CheckboxFlags("ImGuiSliderFlags_InvalidMask_   ", &Mflage, ImGuiSliderFlags_InvalidMask_);
			ImGui::TreePop();
		}

		return;
	}
```