    public enum MouseDirection
    {
        Null,
        Up,
        Down,
    }
    MouseDirection Dir;
    bool activeInput;
    Vector3 mousePos;
    float magnitude;
    //float animationLength;
    void GetInputDirection()
    {
        Dir = MouseDirection.Null;
        if (Input.GetMouseButtonDown(0))
        {
            magnitude = 0;
            activeInput = true;
            mousePos = Input.mousePosition;
        }
        if (Input.GetMouseButton(0) && activeInput)
        {
            //计算鼠标的向量
            //当前鼠标坐标减去鼠标按下时的坐标就可以得到鼠标滑动方向的向量
            Vector3 vec = Input.mousePosition - mousePos;
            //判断向量长度，避免鼠标刚刚滑动就计算他的方向，给一定的长度能够准确判断鼠标滑动方向
            magnitude = vec.magnitude;
            if (vec.magnitude > 0.01f)
            {
                //Vector3.Dot获得点积
                //点积：
                //点积的计算方式为: a·b =| a |·| b | cos < a,b > 其中 | a | 和 | b | 表示向量的模，
                //< a,b > 表示两个向量的夹角。另外在 点积 中，< a,b > 和 < b,a > 夹角是不分顺序的。 
                //所以通过点积，我们其实是可以计算两个向量的夹角的。 
                //另外通过点积的计算我们可以简单粗略的判断当前物体是否朝向另外一个物体:
                //只需要计算当前物体的transform.forward向量与(otherObj.transform.position 
                //– transform.position)的点积即可， 大于0则面对，否则则背对着。当然这个计算也会有一点误差，但大致够用。 

                //然后取它的反余弦，获取到角度
                //Mathf.Acos(f);
                // 以弧度为单位计算并返回参数 f 中指定的数字的反余弦值。

                //在然后Mathf.Rad2（弧度转为度数）
                float angleY = Mathf.Acos(Vector3.Dot(vec.normalized, Vector2.up)) * Mathf.Rad2Deg;
                //判断鼠标在对X和Y的正方向的夹角
                if (angleY < 45)
                {
                    Dir = MouseDirection.Up;
                }
                else if (angleY >= 135)
                {
                    Dir = MouseDirection.Down;
                }
            }
        }
        if (Input.GetMouseButtonUp(0))
        {
            //if (uiCanvas.Find("BG/StepProcess/JieShuiGuan/Image").GetComponent<Image>().fillAmount < 1)
            //{
             //   playerGroup.Find("wo_jieshuiguan").GetComponent<Animation>()["jieshuiguan"].normalizedTime = 0;
             //   playerGroup.Find("wo_jieshuiguan").GetComponent<Animation>()["jieshuiguan"].speed = 0;
             //   uiCanvas.Find("BG/StepProcess/JieShuiGuan/Image").GetComponent<Image>().fillAmount = 0;

                
            //}
            activeInput = false;
        }
        if (Dir == MouseDirection.Up)
        {
          //  uiCanvas.Find("BG/StepProcess/JieShuiGuan/Image").GetComponent<Image>().fillAmount = magnitude / 400.0f;

          //  if (uiCanvas.Find("BG/StepProcess/JieShuiGuan/Image").GetComponent<Image>().fillAmount >= 1)
          //  {
          //      uiCanvas.Find("BG/StepProcess/JieShuiGuan/Image").GetComponent<Image>().fillAmount = 1;
          //      Index++;
                activeInput = false;
          //  }
        
        }
      }