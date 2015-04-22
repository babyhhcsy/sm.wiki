Welcome to the sm wiki!
```java
package cpp.core.web.loanApplyProcess;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.ModelMap;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import com.cpp.core.common.entity.LoanApplyCustProfession;
import com.cpp.core.common.entity.LoanApplyProcess;
import com.cpp.core.common.service.BaseService;
import com.cpp.core.loanApplyCustProfession.service.LoanApplyCustProfessionService;
import com.cpp.core.loanApplyProcess.service.LoanApplyProcessService;

import cpp.core.web.comm.baseweb.SeniorController;
@Controller
@RequestMapping("/loanApplyProcess")
public class LoanApplyProcessController extends SeniorController<LoanApplyProcess, Long>{
	@Autowired
	LoanApplyProcessService loanApplyProcessService;
	@Override
	protected BaseService<LoanApplyProcess, Long> getEntityService() {
		return loanApplyProcessService;
	}
	@ResponseBody
	@RequestMapping("/queryLoanProcessByApplId")
	public Map<String,Object> queryLoanProcessByApplId(ModelMap map,HttpServletRequest request,HttpServletResponse response,LoanApplyCustProfession loanApplyCustProfession){
		Map<String,Object> reuslt = new HashMap<String,Object>();
		this.getParams().put("fapplyid", request.getParameter("fapplyid"));
		List<LoanApplyProcess> LoanApplyProcess = loanApplyProcessService.findByApplyId(this.getParams());
		reuslt.put("list", LoanApplyProcess);
		return reuslt;
	}

}

```