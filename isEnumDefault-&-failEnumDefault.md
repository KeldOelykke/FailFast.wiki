[EnumDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumDefaultFailNoMessage() {
		EFoo referenceA = EFoo.VALUE_A;
		try
		{
			if(checker.isEnumDefault(this, referenceA))
			{
				failer.failEnumDefault(this, "referenceA");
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
	public void testEnumDefaultFailMessage() {
		EBar referenceA = EBar.VALUE_A;
		try
		{
			if(checker.isEnumDefault(this, referenceA))
			{
				failer.failEnumDefault(this, "referenceA", "Extra info goes here");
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
	public void testEnumNullNoFail() {
		EFoo referenceA = null;
		if(checker.isEnumDefault(this, referenceA))
		{
			failer.failEnumDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testEnumNotDefaultNoFail() {
		EFoo referenceA = EFoo.VALUE_B;
		if(checker.isEnumDefault(this, referenceA))
		{
			failer.failEnumDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumChangedDefaultFail() {
		EFoo referenceA = EFoo.VALUE_B;
		checker.setEnumDefault(referenceA);
		try
		{
			if(checker.isEnumDefault(this, referenceA))
			{
				failer.failEnumDefault(this, "referenceA");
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
	public void testEnumChanged2DefaultFail() {
		EFoo referenceA = EFoo.VALUE_B;
		EBar referenceB = EBar.VALUE_A;
		checker.setEnumDefault(referenceA);
		checker.setEnumDefault(referenceB);
		try
		{
			if(checker.isEnumDefault(this, referenceB))
			{
				failer.failEnumDefault(this, "referenceB");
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
	public void testEnumChanged2DefaultNoFail() {
		EFoo referenceA = EFoo.VALUE_A;
		EBar referenceB = EBar.VALUE_A;
		checker.setEnumDefault(referenceA);
		checker.setEnumDefault(EBar.VALUE_B);
		if(checker.isEnumDefault(this, referenceB))
		{
			failer.failEnumDefault(this, "referenceB");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumDefaultTest.testEnumDefaultFailMessage: Enum 'referenceA'(EBar.VALUE_A) is default(EBar.VALUE_A). Extra info goes here.*

*EnumDefaultTest.testEnumChanged2DefaultFail: Enum 'referenceB'(EBar.VALUE_A) is default(EBar.VALUE_A).*

*EnumDefaultTest.testEnumDefaultFailNoMessage: Enum 'referenceA'(EFoo.VALUE_A) is default(EFoo.VALUE_A).*

*EnumDefaultTest.testEnumChangedDefaultFail: Enum 'referenceA'(EFoo.VALUE_B) is default(EFoo.VALUE_B).*

