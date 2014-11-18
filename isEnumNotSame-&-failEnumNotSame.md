[EnumNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumNotSameFailNoMessage() {
		EBar referenceA = null;
		EBar referenceB = EBar.VALUE_B;
		try
		{
			if(checker.isEnumNotSame(this, referenceA, referenceB))
			{
				failer.failEnumNotSame(this, "referenceA", "referenceB");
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
	public void testEnumNotSameFailMessage() {
		EBar referenceA = EBar.VALUE_A;
		EBar referenceB = EBar.VALUE_B;
		try
		{
			if(checker.isEnumNotSame(this, referenceA, referenceB))
			{
				failer.failEnumNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testEnumNotSameNoFail() {
		EBar referenceA = EBar.VALUE_B;
		EBar referenceB = EBar.VALUE_B;
		if(checker.isEnumNotSame(this, referenceA, referenceB))
		{
			failer.failEnumNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumNotSameTest.testEnumNotSameFailMessage: Enum 'referenceA'(EBar.VALUE_A) is NOT same as Enum 'referenceB'(EBar.VALUE_B). Extra info goes here.*

*EnumNotSameTest.testEnumNotSameFailNoMessage: Enum 'referenceA'(null) is NOT same as Enum 'referenceB'(EBar.VALUE_B).*

