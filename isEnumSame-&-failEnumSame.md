[EnumSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumSameFailNoMessage() {
		EBar referenceA = null;
		EBar referenceB = null;
		try
		{
			if(checker.isEnumSame(this, referenceA, referenceB))
			{
				failer.failEnumSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumSameFailMessage() {
		EBar referenceA = EBar.VALUE_B;
		EBar referenceB = EBar.VALUE_B;
		try
		{
			if(checker.isEnumSame(this, referenceA, referenceB))
			{
				failer.failEnumSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testEnumSameNoFail() {
		EBar referenceA = EBar.VALUE_A;
		EBar referenceB = EBar.VALUE_B; 
		if(checker.isEnumSame(this, referenceA, referenceB))
		{
			failer.failEnumSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumSameTest.testEnumSameFailMessage: Enum 'referenceA'(EBar.VALUE_B) is same as Enum 'referenceB'(EBar.VALUE_B). Extra info goes here.*

*EnumSameTest.testEnumSameFailNoMessage: Enum 'referenceA'(null) is same as Enum 'referenceB'(null).*
