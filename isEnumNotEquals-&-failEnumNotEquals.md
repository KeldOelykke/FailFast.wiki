[EnumNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test
	public void testEnumNullNotEqualsEnumNullNoFail() {
		EFoo referenceA = null;
		EFoo referenceB = null;
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumNullNotEqualsEnumNotNullFail() {
		EFoo referenceA = null;
		EFoo referenceB = EFoo.VALUE_A;
		try
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB");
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
	public void testEnumNotNullNotEqualsEnumNullFail() {
		EFoo referenceA = EFoo.VALUE_B;
		EFoo referenceB = null;
		try
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB");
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
	public void testEnumNotEqualsFailNoMessage() {
		EFoo referenceA = EFoo.VALUE_A;
		EFoo referenceB = EFoo.VALUE_B;
		try
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB");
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
	public void testEnumNotEqualsFailMessage() {
		EFoo referenceA = EFoo.VALUE_B;
		EFoo referenceB = EFoo.VALUE_A;
		try
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testEnumNotEqualsNoFail() {
		EFoo referenceA = EFoo.VALUE_B;
		EFoo referenceB = referenceA;
		if(checker.isEnumNotEquals(this, referenceA, referenceB))
		{
			failer.failEnumNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumFooNotEqualsEnumBarFail() {
		EFoo referenceA = EFoo.VALUE_A;
		EBar referenceB = EBar.VALUE_A;
		try
		{
			if(checker.isEnumNotEquals(this, referenceA, referenceB))
			{
				failer.failEnumNotEquals(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*EnumNotEqualsTest.testEnumFooNotEqualsEnumBarFail: Enum 'referenceA'(EFoo.VALUE_A) is NOT equal to Enum 'referenceB'(EBar.VALUE_A).*

*EnumNotEqualsTest.testEnumNotNullNotEqualsEnumNullFail: Enum 'referenceA'(EFoo.VALUE_B) is NOT equal to Enum 'referenceB'(null).*

*EnumNotEqualsTest.testEnumNotEqualsFailNoMessage: Enum 'referenceA'(EFoo.VALUE_A) is NOT equal to Enum 'referenceB'(EFoo.VALUE_B).*

*EnumNotEqualsTest.testEnumNullNotEqualsEnumNotNullFail: Enum 'referenceA'(null) is NOT equal to Enum 'referenceB'(EFoo.VALUE_A).*

*EnumNotEqualsTest.testEnumNotEqualsFailMessage: Enum 'referenceA'(EFoo.VALUE_B) is NOT equal to Enum 'referenceB'(EFoo.VALUE_A). Extra info goes here.*
